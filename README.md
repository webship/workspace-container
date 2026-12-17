# @webship.co/workspace-container

<!-- links:start -->
**Links:** [npm](https://www.npmjs.com/package/@webship.co/workspace-container) · [GitHub](https://github.com/webship/workspace-container) · [Issues](https://github.com/webship/workspace-container/issues) · [Releases](https://github.com/webship/workspace-container/releases) · [Webship Workspace](https://webship.co/docs/webship-workspace/1.0.x)
<!-- links:end -->

The container family's shared base for [Webship Workspace](https://github.com/webship/workspace)
plugins. A runtime plugin (`@webship.co/workspace-docker`, `-lando`, `-docksal`, `-podman`,
`-kubernetes`) is one call plus its runtime:

```ts
import { registerContainer } from '@webship.co/workspace-container';
export function register(api: PluginApi) { registerContainer(api, runtime); }
```

`registerContainer` draws the row menu on every project the runtime recognises (its verbs as
terminal sessions in the project: start, stop, restart, status, logs, shell and the runtime's own,
plus the site link), answers the up/down caption after the row is drawn, and adds the "scaffold a
project file here" option to New folder. The `ContainerRuntime` says what differs: how a folder is
detected as a project, the CLI, how to tell whether it is up, the verbs and their commands.

## Install

```bash
npm install @webship.co/workspace-container
```

In a member plugin of the family, as a dependency. A workspace gets it with that plugin: `bash core/scripts/plugins.sh --require <plugin> --with-needs`.

## Languages

The strings this package draws are in `i18n/en.json`, written from the sources by the core's extractor, and translated in `i18n/ar.json`. A plugin that registers through this package gets them on a dashboard that speaks more than English; an older one shows the English text.

After changing a text a person reads, run `WORKSPACE_APP=<core>/core/workspace-app npm run i18n` and add its translation to each catalog: `npm test` fails on a string that is not in the catalogs.

The owner's words: `label:` in a member plugin's settings names its menu button instead of the provider's, one string or one per language (`label: { en: Acme Cloud, ar: … }`), falling back to the provider's name; `ownerLabel()` in `src/i18n.ts`, read on an older dashboard as its English.

## Sponsor

Webship-js, its step packs, Webship Workspace and its plugins are free and open source. If they help your team, please [sponsor Webship](https://webship.co/sponsor). Sponsorship keeps them working with every new release of the platforms they test.
