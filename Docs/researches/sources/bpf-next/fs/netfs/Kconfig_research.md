# Research: sources/bpf-next/fs/netfs/Kconfig

Source group: `group-003606-6b8247992597`
Grouped report: `Docs/researches/groups/group-003606-6b8247992597_research.md`

## `sources/bpf-next/fs/netfs/Kconfig`
- Purpose: configuration surface for the netfs helper library and FS-Cache support.
- Important configuration:
  - `NETFS_SUPPORT`: tristate gate for the library itself.
  - `NETFS_STATS`: enables local-cache statistics, depends on `NETFS_SUPPORT && PROC_FS`.
  - `NETFS_DEBUG`: enables dynamic debug bits via `/sys/module/netfs/parameters/debug`.
  - `FSCACHE`: enables the generic local caching manager, depends on `NETFS_SUPPORT`.
  - `FSCACHE_STATS`: stats for FS-Cache, depends on `FSCACHE && PROC_FS`, selects `NETFS_STATS`.
- Dependencies/integration:
  - `PROC_FS` controls proc-exported stats.
  - `FSCACHE` is modeled as an extension of `NETFS_SUPPORT`, not a standalone subsystem here.
- Risks:
  - Stats options explicitly trade runtime overhead for observability.
  - `FSCACHE_STATS` implicitly changes `NETFS_STATS` via `select`, which affects build/runtime behavior outside the immediate symbol.
- Study notes:
  - This file describes feature slicing: base netfs helpers, optional debugging/stats, then cache-manager-specific layers.
