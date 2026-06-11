# Research: sources/bpf-next/fs/nfsd/debugfs.c

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfsd/debugfs.c`
- Purpose: Debugfs control surface for selected NFSD read/write I/O behaviors.
- Important symbols/configuration: Creates `/sys/kernel/debug/nfsd/{disable-splice-read,io_cache_read,io_cache_write}` and, for v4, `delegated_timestamps`; getter/setter pairs enforce constraints such as disabling splice-read when direct/dontcache read modes are selected.
- Dependencies/integration: Mutates global NFSD tuning variables such as `nfsd_disable_splice_read`, `nfsd_io_cache_read`, `nfsd_io_cache_write`, and `nfsd_delegts_enabled`.
- Risks/study notes: These settings take immediate global effect across all NFSD namespaces/exports. The setters encode policy coupling, so read-mode changes can implicitly rewrite splice behavior.
