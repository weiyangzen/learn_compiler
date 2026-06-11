# Research: sources/bpf-next/drivers/nvdimm/btt.c

Source group: `group-002930-66481af8ca0f`
Grouped report: `Docs/researches/groups/group-002930-66481af8ca0f_research.md`

## `sources/bpf-next/drivers/nvdimm/btt.c`
- Implements the on-media Block Translation Table (BTT) block device: arena discovery/creation, metadata I/O, map/log management, recovery, and the `submit_bio` read/write path that gives sector-level atomicity on top of an NVDIMM namespace.
- Important symbols are arena metadata helpers (`btt_info_read/write`, `alloc_arena`, `discover_arenas`, `create_arenas`), map/log primitives (`btt_map_read/write`, `btt_log_read`, `btt_flog_write`, `log_set_indices`), runtime structures (`freelist`, `rtt`, `map_locks`), and block-device glue (`btt_submit_bio`, `btt_blk_init`, `nvdimm_namespace_attach_btt`). It depends heavily on `nvdimm_read_bytes` / `nvdimm_write_bytes`, namespace enablement, badblock tracking, `nd_region` lanes, debugfs, and optional block integrity.
- Integration role is central: it consumes `struct nd_btt` configuration from device-management code, publishes a `gendisk`, and coordinates with namespace, badblock, and label/version logic. Main risks/study points are crash-consistency ordering (log before map), old-vs-new log padding scheme detection, busy-wait RTT/read race handling, error-flag clearing paths that may force read-only semantics, and many alignment assumptions guarded only by warnings.
