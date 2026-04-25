# GhQuerry

> Plataforma académica para explorar **developers** y **repositorios** de GitHub.

GhQuerry es el proyecto del curso **MISO-4104 — Conceptos básicos de ingeniería de software para la web** de la Universidad de los Andes. Su objetivo es servir como banco de pruebas para aplicar las prácticas modernas de desarrollo web: arquitectura por componentes, renderizado del lado del servidor (SSR), tipado estricto, hidratación, CI/CD y despliegue continuo a producción.

## Sitio en producción

- **App:** https://yoimar-uniandes.github.io/MISO-4104-ANGULAR-PRACTICE-ASSESSMENT/
- **Repositorio:** https://github.com/yoimar-uniandes/MISO-4104-ANGULAR-PRACTICE-ASSESSMENT
- **Curso:** Conceptos básicos de ingeniería de software para la web (MISO-4104)

## Stack

| Capa            | Tecnología                                            |
| --------------- | ----------------------------------------------------- |
| Framework       | Angular 21 (standalone, signals, control flow)        |
| Renderizado     | SSR + prerender (`@angular/ssr`)                      |
| Lenguaje        | TypeScript 5.9 (`strict`, `noUncheckedIndexedAccess`) |
| Estilos         | CSS puro (BEM + custom properties)                    |
| Tests           | Vitest 4 + jsdom                                      |
| Linter / Format | ESLint flat config + Prettier                         |
| CI/CD           | GitHub Actions + release-please                       |
| Despliegue      | GitHub Pages (`gh-pages` branch)                      |
| Contenedores    | Docker multi-stage (dev + production)                 |

## Características

- **Listado de developers** vía dataset JSON remoto.
- **Listado de repositorios** vía dataset JSON remoto.
- **Maestro–detalle** para developers y repositorios.
- **SEO completo** por ruta (Open Graph, Twitter Cards, canonical).
- **Hero animado** con logo 3D interactivo y grafo neuronal de fondo.
- **Layout responsive** con navbar y footer institucional.
- **Despliegue estático** mediante prerender + TransferState.

## Convenciones de desarrollo

- **Gitflow:** `feature/* → develop → main`. Hotfixes desde `hotfix/*` directo a `main`.
- **Conventional Commits:** obligatorios para que release-please construya el changelog.
- **Branch protection:** `main` y `develop` están protegidas; los merges sólo se permiten vía PR con CI verde.
- **Releases:** automáticos al mergear a `main` (release-please).

## Documentación

Usa la barra lateral para navegar:

- **[Home](Home)** — esta página.
- **[Historias de Usuario](Historias-de-Usuario)** — backlog funcional del proyecto.

---

_Universidad de los Andes — MISO-4104 · 2026-1_
