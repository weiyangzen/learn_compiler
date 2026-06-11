# Research: sources/bpf-next/fs/cachefiles/Kconfig

Source group: `group-003551-b237bf66ab3b`
Grouped report: `Docs/researches/groups/group-003551-b237bf66ab3b_research.md`

## `sources/bpf-next/fs/cachefiles/Kconfig`
- **Purpose:** Build-time feature selection for CacheFiles, the filesystem-backed FS-Cache backend.
- **Important symbols/config:** `CACHEFILES` enables the module; `CACHEFILES_DEBUG` gates runtime debug controls; `CACHEFILES_ERROR_INJECTION` enables a sysctl-driven fault injector; `CACHEFILES_ONDEMAND` enables userspace-assisted cache-miss fetching.
- **Dependencies:** Requires `NETFS_SUPPORT`, `FSCACHE`, and `BLOCK`; error injection additionally needs `SYSCTL`.
- **Integration role:** Controls which source files and code paths are compiled, especially `error_inject.c` and `ondemand.c`.
- **Risks:** `CACHEFILES_ONDEMAND` materially changes behavior by shifting miss handling to userspace; `CACHEFILES_DEBUG` and fault injection expand operational/testing surface.
- **Study notes:** Match these symbols against `Makefile` conditionals and `#ifdef CONFIG_CACHEFILES_*` sections in `internal.h`, `daemon.c`, and `ondemand.c`.
