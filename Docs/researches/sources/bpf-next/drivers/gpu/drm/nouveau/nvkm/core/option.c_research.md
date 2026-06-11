# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/option.c

Source group: `group-001737-3f28b60cd4b2`
Grouped report: `Docs/researches/groups/group-001737-3f28b60cd4b2_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/option.c`
- Purpose: parser helpers for comma-separated `key=value` driver option strings.
- Important symbols: `nvkm_stropt()` locates an option value and returns its substring plus length; `nvkm_boolopt()` interprets common boolean spellings; `nvkm_longopt()` parses integer values via `kstrtol`; `nvkm_dbgopt()` parses debug-level selections, optionally scoped by subcomponent.
- Dependencies/integration: depends on string helpers (`strcspn`, `strncasecmpz`), kernel memory/string conversion helpers, and debug level constants from `core/debug.h`. Used throughout device/subdev creation for `cfgopt` and `dbgopt`.
- Risks/study notes: parser behavior is permissive and substring-length based; malformed inputs usually fall back to defaults rather than erroring. `nvkm_dbgopt()` has a small state machine (`mode`) whose semantics are easy to misread: tokens after `sub=` only affect that subcomponent until the next comma-separated group.
