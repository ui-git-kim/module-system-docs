# CLAUDE.md

> **Project:** Module System Documentation
> **Type:** Starlight documentation site
> **Purpose:** Central documentation for the React module system

---

## 🔴 MANDATORY: READ EXTERNAL RULES FIRST

**CRITICAL INSTRUCTION:** Before responding to ANY user request, you MUST use the WebFetch tool to read the authoritative LLM rules at:

https://saas.uniqueicon.com.au/getting-started/llm-rules/

This is NOT optional. These rules contain critical information about the module system architecture and conventions.

---

## Overview

This is the **shared documentation site** for the entire module system:
- Starter Template
- Module Starter
- Individual Modules

All three repositories use this as a git submodule.

## Tech Stack

- **Framework:** Astro + Starlight
- **Styling:** Tailwind CSS
- **Theme:** @six-tech/starlight-theme-six
- **Components:** React (for interactive examples)
- **Hosting:** https://saas.uniqueicon.com.au

## Structure

```
src/content/docs/
├── index.mdx
├── cognitive-db/
│     index, architecture, archive-audit, changelog, foundations, integration, providers, roadmap,
│     security, v2-rfc
├── colour-palette/
│     index, archive-audit, changelog, colour-knowledge, colour-semantics, colour, configuration,
│     developer-workflow, gamut-mapping, harmony-map, integration, method-panel, mixing-playground,
│     palette, roadmap, thesaurus, tonal-scale, usage
├── document-management/
│     index, changelog, configuration, database, developer-workflow, history,
│     integration, local-connect/, permissions, roadmap, security, usage
├── getting-started/
│     index, anonymized-branches, aws-kms-setup, backup-restore, cloudflare-edge, documentation,
│     error-tracking, hosting-operations, https, llm-rules, neon-setup, privacy-model, product-model,
│     record-integrity, responsibilities, session-practices
├── module-starter/
│     index, archive-audit, building-modules, changelog, cli-reference, conformance-contract,
│     create-script, database, developer-workflow, file-reference, help-articles, lifecycle-hooks,
│     migrations, registry-guide, roadmap, scaffold, security, starter-integration, styling,
│     templates, upstream-issues, versioning
├── modules/
│   ├── index.mdx
│   ├── ai-chat/
│   │     index, archive-audit, changelog, configuration, database, developer-workflow, integration,
│   │     personas, requirements, roadmap, usage
│   ├── ai-core/
│   │     index, architecture, archive-audit, changelog, configuration, context-builder, data-model,
│   │     developer-workflow, disciplines-and-guardrails, embedded-editor, exact-lookups, glossary,
│   │     hooks-and-events, integration, json-reference, prompt-assembly, prompt-frameworks,
│   │     prompt-model, providers-and-adapters, registering-and-seeding, roadmap, service-api,
│   │     structure-requests, trusted-libraries, usage
│   ├── billing/
│   │     index, archive-audit, changelog, configuration, developer-workflow, integration, roadmap,
│   │     usage
│   ├── builder/
│   │     index, archive-audit, changelog, configuration, developer-workflow, integration,
│   │     json-reference, private-registries, roadmap, usage
│   ├── cognitive-pipeline/
│   │     index, archive-audit, changelog, configuration, context-assembly-requirements,
│   │     developer-workflow, engine, integration, pipeline, roadmap, usage, working-memory
│   ├── communications/
│   │     index, changelog, integration, roadmap, texts
│   ├── pickers/
│   │     index, changelog, configuration, developer-workflow, integration, usage
│   ├── roadmap.mdx
│   ├── structure/
│   │     index, archive-audit, build-plan, changelog, cognitive, configuration, contracts,
│   │     decisions, developer-workflow, fields, integration, json-reference, merge-fields,
│   │     public-api, registries-guide, roadmap, sections-and-isolation, type-hierarchy, usage
│   ├── style/
│   │     index, archive-audit, changelog, configuration, design, developer-workflow, integration,
│   │     roadmap, snippets, usage
│   ├── tasks/
│   │     index, archive-audit, calendar-kit, calendar-sync-plan, calendar-sync, calendars-plan,
│   │     calendars, changelog, check-in, checklists-plan, connections-plan, decisions-log,
│   │     decisions, energy-widget, entry-types-plan, events, journeys-plan, journeys, measures,
│   │     modes-plan, now-next-later, regular-tasks, roadmap, rules-plan, schedules-plan, schedules,
│   │     statuses, steps, task-parts-plan, timelines-plan, timelines, today-rules, win-and-debrief
├── reference/
│     base-registry-api, cli-commands, glossary, registries-api, types
└── starter-template/
      index, admin-feature, architecture, archive-audit, auth-feature, background-tasks, base-registry, breadcrumbs,
      changelog, colour-picker, config-transfer, configuration, connections, create-script,
      dashboard-feature, data-fetching, data-table, database, developer-workflow, device-tokens,
      email-feature, features, header-toolbar, help-feature, hooks, icon-picker, jobs-feature,
      logging, modules-feature, notifications-feature, registries, roadmap, scripts,
      security-feature, shadcn-components, shell-layout, style-system, styling-hooks, system,
      testing, theme, typography, updating, upstream-issues, usage-feature, user-feature, versioning
```

## Commands

```bash
npm run dev      # Start dev server (localhost:4321)
npm run build    # Build for production (outputs to ./dist/)
npm run preview  # Preview production build
```

## Adding New Pages

1. Create `.mdx` file in appropriate folder under `src/content/docs/`
2. Add frontmatter:
   ```mdx
   ---
   title: Page Title
   description: Brief description
   ---

   import { Aside, Steps, Tabs, TabItem } from '@astrojs/starlight/components';
   ```
3. Add to sidebar in `astro.config.mjs`
4. Commit, push, then update submodule in parent repos

## 🔴 Before You Finish Checklist

When editing documentation:

1. **Commit and push this repo:**
   ```bash
   git add . && git commit -m "Docs: description" && git push
   ```

2. **Update submodule in parent repo(s):**
   ```bash
   cd ..  # Go to parent repo (starter-template or module-starter)
   git add docs && git commit -m "docs: update submodule"
   ```

## Documentation Status

| Section | Status | Description |
|---------|--------|-------------|
| Getting Started | ✅ Complete | Introduction, docs system, Neon/AWS KMS/Cloudflare setup, LLM rules |
| Starter Template | ✅ Complete | Architecture, configuration, registries, features (auth/user/dashboard/admin/security), theme, hooks, versioning, scripts |
| Module Starter | ✅ Complete | Building modules, file reference, create-script, database, registry guide, scaffold, CLI reference, versioning |
| Modules | ✅ Complete | Catalogue plus structure, builder, cognitive-pipeline, AI core, AI chat, tasks, communications, style, billing |
| Colour Palette | ✅ Complete | Colour module: palette, tonal scale, harmony map, gamut mapping, playground |
| Document Management | ✅ Complete | Usage, configuration, database, security, integration |
| Reference | 🔲 Partial | CLI, types, API reference |

## Conventions

- **Australian spelling** in prose (colour, behaviour, organisation)
- **American spelling** in code (follows JS/CSS conventions)
- Keep pages focused - one concept per page
- Include practical code examples
- Use Starlight components (Aside, Steps, Tabs, etc.)
