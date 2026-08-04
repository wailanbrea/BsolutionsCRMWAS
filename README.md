# BsolutionsCRMWAS — WhatsApp Business CRM Platform

> **BsolutionsCRMWAS** es un CRM empresarial auto-hospedable para WhatsApp® Business API basado en la arquitectura de `wacrm`. Incluye Inbox multi-agente en tiempo real, gestión de contactos, embudos de venta (Pipelines/Deals), envíos masivos (Broadcasts), automatizaciones No-Code e integración asistida por IA.

[![Next.js 16](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)](https://nextjs.org)
[![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20Auth-3ecf8e?logo=supabase)](https://supabase.com)
[![WhatsApp API](https://img.shields.io/badge/WhatsApp-Cloud%20API-25D366?logo=whatsapp)](https://developers.facebook.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-violet.svg)](./LICENSE)

---

## 🚀 Características Principales

- **Inbox Multi-Agente**: Bandeja de entrada compartida en tiempo real integrada con la API oficial de WhatsApp Business.
- **Gestión de Cuentas Multi-Tenant**: Arquitectura con soporte multi-usuario por organización (`accounts`), asignación de roles (`owner`, `admin`, `agent`, `viewer`) e invitaciones por token.
- **Seguridad Criptográfica**: Cifrado AES-256-GCM para tokens de acceso de Meta y claves de API almacenadas en base de datos.
- **Embudos de Ventas (Pipelines / Deals)**: Tablero Kanban interactivo para el seguimiento de oportunidades comerciales vinculadas a conversaciones.
- **Envíos Masivos (Broadcasts)**: Envío programado y masivo mediante plantillas pre-aprobadas de Meta con sustitución dinámica de variables.
- **Automatizaciones No-Code & Flujos**: Motor visual de disparadores de mensajes entrantes, palabras clave y respuestas automáticas.
- **Asistente de Inteligencia Artificial**: Generación de borradores de respuestas y bot con base de conocimientos personalizada (FAQ / Documentos).

---

## 🛠️ Stack Tecnológico

- **Frontend & App**: Next.js 16 (App Router), React 19, Tailwind CSS v4, Lucide Icons, Next-Intl (Español/Inglés).
- **Backend & Base de Datos**: Supabase (PostgreSQL, Auth, Realtime, Storage, Row Level Security - RLS).
- **Integración WhatsApp**: Meta WhatsApp Business Cloud API (v21.0 / v25.0).
- **Criptografía**: Node.js `crypto` (AES-256-GCM).

---

## 📋 Guía Completa de Despliegue e Instalación

### 1. Requisitos Previos

- Node.js `v18.0.0` o superior (Recomendado Node 20 / 22 LTS).
- Proyecto activo en **Supabase** (URL del proyecto, `ANON_KEY` y `SERVICE_ROLE_KEY`).
- Aplicación creada en **Meta for Developers** con el producto **WhatsApp Business** activo.

---

### 2. Configuración de Variables de Entorno (`.env.local`)

Crea un archivo `.env.local` en la raíz del proyecto con la siguiente estructura:

```env
# Supabase Project Credentials
NEXT_PUBLIC_SUPABASE_URL=https://<tu-proyecto-ref>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI...

# Seguridad y Meta WhatsApp Integration
ENCRYPTION_KEY=<cadena_hex_de_64_caracteres>
META_APP_ID=1414284670761939
META_APP_SECRET=tu_app_secret_de_meta

# Configuración del Sitio
NEXT_PUBLIC_SITE_URL=http://localhost:3000
NEXT_PUBLIC_APP_LOCALE=es
WHATSAPP_TEMPLATES_DRY_RUN=true
```

> **Nota sobre `ENCRYPTION_KEY`**: Debe ser una cadena hexadecimal de exactamente 64 caracteres. Puedes generarla en terminal ejecutando:
> ```bash
> node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
> ```

---

### 3. Ejecución de Migraciones de Base de Datos en Supabase

Las migraciones de la base de datos se encuentran en `supabase/migrations/` (o consolidadas en `supabase/combined_migrations.sql`). 

Deben ejecutarse en el **SQL Editor** de Supabase en el orden correcto:

1. **Esquema Inicial (001 a 006)**: Crea las tablas de `profiles`, `contacts`, `tags`, `conversations`, `messages`, `whatsapp_config`, `message_templates`, `pipelines`, `deals`, `broadcasts`, `automations`.
2. **Esquema Multi-Tenant y Cuentas (017 a 021)**: Crea las tablas `accounts`, `account_invitations`, añade el helper `is_account_member(account_id)` y la columna `beta_features` en `profiles`.
3. **Módulos Extendidos (022 a 036)**: Deduplicación de contactos, llaves de API (`api_keys`), notificaciones, webhooks y conocimiento de IA.

---

### 4. Configuración de Meta WhatsApp Business API

1. Ingresa a **[Meta for Developers](https://developers.facebook.com/apps/)** y selecciona tu aplicación (ejemplo: `Bsolutions.dev`).
2. Ve a **Casos de uso** / **WhatsApp** / **Configuración básica** / **API Testing**.
3. Copia los siguientes identificadores:
   - **Phone Number ID**: `1324695097386879`
   - **WhatsApp Business Account ID (WABA ID)**: `1614728986982139`
   - **Access Token**: Haz clic en **Generar identificador** para obtener el token que empieza por `EAA...`.
4. En tu CRM (`http://localhost:3000`), ve a **Settings ⚙️ → WhatsApp** y pega las credenciales. Haz clic en **Save Configuration**.
5. **Configuración de Webhooks**:
   - En Meta for Developers → **WhatsApp** → **Configuración**.
   - **URL de respuesta (Callback URL)**: `https://<tu-dominio-o-ngrok>/api/whatsapp/webhook`
   - **Token de verificación (Verify Token)**: El token personalizado definido en el CRM.
   - **Campos del webhook suscritos**: Selecciona `messages`.

---

### 5. Ejecución en Entorno Local

```bash
# Instalar dependencias
npm install

# Iniciar servidor de desarrollo
npm run dev
```

Abre tu navegador en [http://localhost:3000](http://localhost:3000).

Para probar la recepción de Webhooks en desarrollo local, inicia un túnel con **ngrok**:
```bash
npx ngrok http 3000
```

---

### 6. Despliegue en Producción (Hostinger / VPS / Vercel)

#### Opción A: Hostinger (Recomendado)
1. Conecta tu repositorio de GitHub `https://github.com/wailanbrea/BsolutionsCRMWAS.git` en **Hostinger hPanel → Node.js Apps**.
2. Configura las variables de entorno en el panel de Hostinger.
3. Haz push a la rama `main`. Hostinger compilará y ejecutará el proyecto automáticamente con HTTPS habilitado.

#### Opción B: Docker / VPS
```bash
# Construir la imagen
docker build -t bsolutions-crm-was .

# Ejecutar el contenedor
docker run -d -p 3000:3000 --env-file .env.local bsolutions-crm-was
```

---

## 📂 Credenciales por Defecto del Usuario Administrador

- **Usuario**: `admin@wacrm.local`
- **Contraseña**: `AdminPassword123!`

---

## 📜 Licencia

Distribuido bajo la Licencia MIT. Ver `LICENSE` para más detalles.
