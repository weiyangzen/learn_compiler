# Research: sources/bpf-next/fs/netfs/Makefile

Source group: `group-003606-6b8247992597`
Grouped report: `Docs/researches/groups/group-003606-6b8247992597_research.md`

## `sources/bpf-next/fs/netfs/Makefile`
- Purpose: build composition for the `netfs` library object.
- Important symbols/configuration:
  - Always-built objects under `CONFIG_NETFS_SUPPORT`: buffered/direct read/write paths, iterator/locking/misc/object helpers, read/write collect/retry/issue units, rolling buffer support.
  - Conditional objects:
    - `stats.o` under `CONFIG_NETFS_STATS`
    - FS-Cache units under `CONFIG_FSCACHE`
    - `fscache_proc.o` only when `CONFIG_PROC_FS=y`
    - `fscache_stats.o` under `CONFIG_FSCACHE_STATS`
  - Final linkage: `obj-$(CONFIG_NETFS_SUPPORT) += netfs.o`
- Dependencies/integration:
  - Confirms that netfs is a single aggregate library object with optional FS-Cache augmentation rather than separate modules per feature.
- Risks:
  - Conditional compilation means behavior and available helpers differ materially across configs; code reading must always track `CONFIG_FSCACHE`, `CONFIG_PROC_FS`, and stats options.
- Study notes:
  - Use this as the roadmap for navigating the subsystem: buffered/direct I/O, collection/retry helpers, then cache-specific backend glue.
