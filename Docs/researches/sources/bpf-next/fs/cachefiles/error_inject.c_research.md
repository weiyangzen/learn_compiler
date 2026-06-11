# Research: sources/bpf-next/fs/cachefiles/error_inject.c

Source group: `group-003551-b237bf66ab3b`
Grouped report: `Docs/researches/groups/group-003551-b237bf66ab3b_research.md`

## `sources/bpf-next/fs/cachefiles/error_inject.c`
- **Purpose:** Registers a sysctl knob for runtime error injection.
- **Important symbols:** global `cachefiles_error_injection_state`, `cachefiles_register_error_injection()`, `cachefiles_unregister_error_injection()`, sysctl table `cachefiles/error_injection`.
- **Dependencies:** `CONFIG_CACHEFILES_ERROR_INJECTION`, sysctl core.
- **Integration role:** Supplies the backing state used by inline helpers in `internal.h` (`cachefiles_inject_{read,write,remove}_error()`).
- **Risks:** Very small, but faults affect many VFS operations across the module; behavior depends on bit interpretation in `internal.h`.
- **Study notes:** Read together with all `cachefiles_inject_*()` call sites to see which operations are faultable.
