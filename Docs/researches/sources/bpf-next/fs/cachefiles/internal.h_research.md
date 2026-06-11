# Research: sources/bpf-next/fs/cachefiles/internal.h

Source group: `group-003551-b237bf66ab3b`
Grouped report: `Docs/researches/groups/group-003551-b237bf66ab3b_research.md`

## `sources/bpf-next/fs/cachefiles/internal.h`
- **Purpose:** Internal type definitions, feature shims, prototypes, debug/assert macros, and small inline helpers for the CacheFiles module.
- **Important symbols:** core structs `cachefiles_cache`, `cachefiles_volume`, `cachefiles_object`, `cachefiles_req`, `cachefiles_ondemand_info`; content enum `cachefiles_content`; cache flags (`READY`, `DEAD`, `CULLING`, `STATE_CHANGED`, `ONDEMAND_MODE`); error macros `cachefiles_io_error*`; credential wrappers `cachefiles_begin_secure()/end_secure()`.
- **Dependencies:** FS-Cache, security/cred, xarray, optional on-demand and error injection configs, tracepoints.
- **Integration role:** Defines the internal ABI across all cachefiles source files. It also centralizes optional-feature stubs so callers can stay simple when configs are disabled.
- **Risks:** Many invariants are implicit in flags, refcounts, and `object->file` / `ondemand` presence. The error macro marks the cache dead and may flush requests, so it has large side effects.
- **Study notes:** Read this before the `.c` files. It provides the state model, cross-file function map, and the config-conditioned behavior surface.
