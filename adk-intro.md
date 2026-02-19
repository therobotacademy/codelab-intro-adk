---
title: Introducción a Google ADK con Python
summary: Aprende a construir agentes de IA con Google Agent Development Kit (ADK) paso a paso.
authors: Bernardo Ronquillo
duration: 45
---
## Bienvenida y Visión General

En este codelab aprenderás a construir un **agente de IA** usando el Google Agent Development Kit (ADK), una herramienta poderosa para crear aplicaciones conversacionales inteligentes.

> aside positive
> **¿Qué aprenderás?**
> Al finalizar este codelab serás capaz de crear agentes con herramientas personalizadas, conectarte a APIs externas y orquestar múltiples agentes.

### ¿Qué es Google ADK?

Google ADK (Agent Development Kit) es un framework flexible para desarrollar y desplegar agentes de IA. Sus características principales son:

- **Model-agnostic**: Compatible con Gemini, GPT-4 y otros modelos
- **Framework-agnostic**: Funciona con LangChain, LlamaIndex, etc.
- **Production-ready**: Diseñado para entornos de producción

### Arquitectura general

El ADK sigue un patrón de arquitectura modular:

| Componente           | Descripción                                        |
| -------------------- | --------------------------------------------------- |
| **LlmAgent**   | Agente principal que gestiona la conversación      |
| **Tools**      | Funciones que el agente puede invocar               |
| **MCPToolset** | Conjunto de herramientas via Model Context Protocol |
| **Runner**     | Ejecutor del agente en local o cloud                |

---

## Antes de Comenzar

duration: 5

Asegúrate de tener todo lo necesario antes de empezar.

### Requisitos previos

- Python **3.10 o superior**
- Una cuenta de Google Cloud con facturación habilitada
- Acceso a la API de Gemini

> aside negative
> **Importante:** Sin una cuenta de Google Cloud con facturación activa no podrás completar algunos pasos de este codelab.

### Verificar tu entorno

Comprueba tu versión de Python:

```bash
python --version
# Debe mostrar Python 3.10.x o superior
```

Instala las herramientas de Google Cloud:

```bash
# Instalar gcloud CLI
curl -O https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-cli-linux-x86_64.tar.gz
tar -xf google-cloud-cli-linux-x86_64.tar.gz
./google-cloud-sdk/install.sh
```

Autentica tu cuenta:

```bash
gcloud auth login
gcloud config set project YOUR_PROJECT_ID
```

---

## Instalación de ADK

duration: 8

Con el entorno listo, instalamos las dependencias del proyecto.

### Crear el entorno virtual

```bash
# Crear directorio del proyecto
mkdir mi-agente-adk && cd mi-agente-adk

# Crear entorno virtual
python -m venv .venv
source .venv/bin/activate  # En Windows: .venv\Scripts\activate
```

### Instalar dependencias

```bash
pip install google-adk google-generativeai python-dotenv
```

### Configurar variables de entorno

Crea un fichero `.env` en la raíz del proyecto:

```bash
cat > .env << EOF
GOOGLE_GENAI_USE_VERTEXAI=TRUE
GOOGLE_CLOUD_PROJECT=tu-project-id
GOOGLE_CLOUD_LOCATION=us-central1
GOOGLE_API_KEY=tu-api-key
EOF
```

> aside tip
> **Tip:** Añade `.env` a tu `.gitignore` para no exponer credenciales en repositorios públicos.

---

## Crear tu Primer Agente

duration: 12

¡Manos a la obra! Vamos a crear un agente conversacional básico.

### Estructura del proyecto

```
mi-agente-adk/
├── .env
├── agent.py
├── tools.py
└── requirements.txt
```

### Definir las herramientas

Crea el fichero `tools.py`:

```python
import httpx
from datetime import datetime

def get_current_time(timezone: str = "UTC") -> dict:
    """Obtiene la hora actual en una zona horaria.
  
    Args:
        timezone: La zona horaria (e.g., "Europe/Madrid", "UTC")
  
    Returns:
        Dict con la hora actual y la zona horaria
    """
    now = datetime.now()
    return {
        "time": now.strftime("%H:%M:%S"),
        "date": now.strftime("%Y-%m-%d"),
        "timezone": timezone
    }

def search_wikipedia(query: str) -> dict:
    """Busca información en Wikipedia.
  
    Args:
        query: Término de búsqueda
  
    Returns:
        Dict con el resumen del artículo
    """
    try:
        url = f"https://en.wikipedia.org/api/rest_v1/page/summary/{query}"
        response = httpx.get(url, timeout=10)
        data = response.json()
        return {
            "title": data.get("title", ""),
            "summary": data.get("extract", "No encontrado"),
            "url": data.get("content_urls", {}).get("desktop", {}).get("page", "")
        }
    except Exception as e:
        return {"error": str(e)}
```

### Crear el agente principal

Crea el fichero `agent.py`:

```python
import asyncio
from dotenv import load_dotenv
from google.adk.agents import LlmAgent
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService
from google.genai import types

from tools import get_current_time, search_wikipedia

load_dotenv()

# Instrucciones del sistema
SYSTEM_PROMPT = """
Eres un asistente inteligente y amigable. 
Tienes acceso a herramientas para:
- Consultar la hora actual
- Buscar información en Wikipedia

Usa estas herramientas cuando el usuario las necesite.
Responde siempre en el idioma del usuario.
"""

# Crear el agente
root_agent = LlmAgent(
    model="gemini-2.0-flash",
    name="asistente_general",
    description="Agente de propósito general con acceso a tiempo y Wikipedia",
    instruction=SYSTEM_PROMPT,
    tools=[get_current_time, search_wikipedia],
)

async def main():
    """Punto de entrada principal."""
    session_service = InMemorySessionService()
    runner = Runner(
        agent=root_agent,
        app_name="mi-agente",
        session_service=session_service
    )
  
    # Crear sesión
    session = await session_service.create_session(
        app_name="mi-agente",
        user_id="usuario-001"
    )
  
    print("🤖 Agente listo. Escribe 'salir' para terminar.\n")
  
    while True:
        user_input = input("Tú: ").strip()
        if user_input.lower() in ['salir', 'exit', 'quit']:
            break
        if not user_input:
            continue
          
        # Enviar mensaje al agente
        response = await runner.run_async(
            user_id="usuario-001",
            session_id=session.id,
            new_message=types.Content(
                role="user",
                parts=[types.Part(text=user_input)]
            )
        )
      
        # Mostrar respuesta
        for event in response:
            if event.is_final_response():
                print(f"Agente: {event.content.parts[0].text}\n")

if __name__ == "__main__":
    asyncio.run(main())
```

---

## Ejecutar y Probar

duration: 8

Momento de ver nuestro agente en acción.

### Ejecución en terminal

```bash
python agent.py
```

Deberías ver:

```
🤖 Agente listo. Escribe 'salir' para terminar.

Tú: ¿Qué hora es?
Agente: Son las 14:32:15 (UTC). ¿En qué zona horaria te encuentras?

Tú: Busca información sobre Python
Agente: Python es un lenguaje de programación de alto nivel...
```

### UI Web con ADK

ADK incluye una interfaz web para desarrollo. Ejecuta:

```bash
adk web
```

Abre tu navegador en `http://localhost:8000` y verás la interfaz de pruebas del agente.

> aside positive
> **Tip:** La UI web de ADK muestra el razonamiento del agente paso a paso, muy útil para depurar.

### Ejecutar tests

```bash
python -m pytest tests/ -v
```

---

## Despliegue en Cloud Run

duration: 10

Desplegamos nuestro agente a producción con Google Cloud Run.

### Crear el Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8080

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8080"]
```

### Crear el servidor web

```python
# app.py - servidor FastAPI para Cloud Run
from fastapi import FastAPI
from pydantic import BaseModel
from google.adk.agents import LlmAgent
from tools import get_current_time, search_wikipedia

app = FastAPI()

agent = LlmAgent(
    model="gemini-2.0-flash",
    name="asistente_web",
    tools=[get_current_time, search_wikipedia],
)

class Message(BaseModel):
    text: str
    session_id: str = "default"

@app.post("/chat")
async def chat(message: Message):
    # Procesar mensaje con el agente
    response = await agent.process(message.text)
    return {"response": response}

@app.get("/health")
def health():
    return {"status": "ok"}
```

### Desplegar a Cloud Run

```bash
# Build y push de la imagen
gcloud run deploy mi-agente \
  --source . \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars GOOGLE_CLOUD_PROJECT=tu-project-id

# Ver la URL del servicio
gcloud run services describe mi-agente \
  --region us-central1 \
  --format 'value(status.url)'
```

> aside negative
> **Seguridad:** Para producción, usa `--no-allow-unauthenticated` y gestiona la autenticación con IAM.

---

## ¡Enhorabuena!

Has completado el codelab de Google ADK con Python. Ahora sabes cómo:

- ✅ Configurar un entorno de desarrollo para ADK
- ✅ Crear herramientas personalizadas para tu agente
- ✅ Construir un agente con `LlmAgent`
- ✅ Ejecutar y probar el agente localmente
- ✅ Desplegar el agente en Google Cloud Run

### Próximos pasos

Explora estos recursos para seguir aprendiendo:

- [Documentación oficial de ADK](https://google.github.io/adk-docs/)
- [Ejemplos en GitHub](https://github.com/google/adk-samples)
- [Vertex AI Agent Engine](https://cloud.google.com/vertex-ai/generative-ai/docs/agent-engine/overview)

### Limpieza de recursos

Para evitar cargos innecesarios en Google Cloud:

```bash
# Eliminar el servicio de Cloud Run
gcloud run services delete mi-agente --region us-central1

# O eliminar el proyecto completo
gcloud projects delete tu-project-id
```
