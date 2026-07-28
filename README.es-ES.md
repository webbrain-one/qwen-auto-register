# AutoRegister - Registro de Qwen + Activación + Enlace de Autenticación Remota

Objetivos de la versión actual:

1. Registro automático de cuenta de Qwen.
2. Activación automática a través de correo electrónico.
3. Traspaso al proceso de autenticación del enlace de inicio de sesión de la CLI Proxy API remota.

La lógica relacionada con OAuth local, escritura de archivos de autenticación locales, notificaciones CPA y OpenClaw Gateway ha sido archivada y no se ejecuta en el flujo activo actual.

## Flujo Actual

1. Un proveedor de correo temporal genera un correo electrónico (Mail.tm / 1secMail / Cloud Mail).
2. Se abre la página de registro de Qwen y se envía el registro.
3. Se realiza un sondeo (polling) del correo para obtener el enlace de activación y abrirlo.
4. Se llama a la API de gestión remota para obtener el enlace de inicio de sesión.
5. Se abre el enlace de inicio de sesión y se sondea el estado de autenticación remota.
6. El archivo de autenticación es mantenido por el servicio de la CLI Proxy API remota.

## Instalación

```bash
pip install -r requirements.txt
playwright install chromium
```

## Inicio Rápido (Windows)

```powershell
.\scripts\start.ps1
```

Por defecto, se iniciará la consola web (puerto 18080). Se recomienda no añadir `-SkipInstall` la primera vez. Una vez que las dependencias estén preparadas, puede usar:

```powershell
.\scripts\start.ps1 -SkipInstall
```

Abra el navegador y visite:

```text
http://127.0.0.1:18080
```

Si desea la GUI de escritorio:

```powershell
.\scripts\start.ps1 -Mode gui
```

## Inicio con Docker Compose

```bash
docker compose up -d --build
```

Visite:

```text
http://127.0.0.1:18080
```

Detener:

```bash
docker compose down
```

## Configuraciones Clave

### Modo de API de Gestión Remota

```dotenv
QWEN_AUTH_MODE=cli-proxy-api-remote
CLI_PROXY_API_BASE_URL=http://your-server:8056
CLI_PROXY_API_KEY=your-management-key
```

### Proxy del Navegador (Páginas de registro/activación/autorización)

El navegador de Playwright leerá los proxies según el siguiente orden de prioridad:

1. QWEN_PLAYWRIGHT_PROXY
2. PLAYWRIGHT_PROXY
3. HTTPS_PROXY
4. HTTP_PROXY

Ejemplo:

```dotenv
QWEN_PLAYWRIGHT_PROXY=http://127.0.0.1:7897
QWEN_PLAYWRIGHT_PROXY_BYPASS=127.0.0.1,localhost,192.168.10.219
```

Si el proxy está en el host mientras usa Docker, utilice `host.docker.internal`:

```dotenv
HTTP_PROXY=http://host.docker.internal:7897
HTTPS_PROXY=http://host.docker.internal:7897
```

### Proveedor de Correo Temporal (Ejemplo de Cloud Mail)

```dotenv
AUTO_REGISTER_EMAIL_PROVIDER=cloudflare
CLOUDFLARE_TEMP_EMAIL_BASE_URL=https://your-mail-host
ADMIN_EMAIL=admin@your-domain.com
ADMIN_PASSWORDS=["your-password"]
```

Opcional:

```dotenv
CLOUDFLARE_TEMP_EMAIL_DOMAIN=your-domain.com
```

## Notas sobre el Archivo

Documentos de explicación del archivo:

1. src/auto_register/archive/README.md
2. src/auto_register/integrations/ARCHIVED_LEGACY.md
3. src/auto_register/utils/ARCHIVED_LEGACY.md
4. src/auto_register/writer/ARCHIVED_LEGACY.md
