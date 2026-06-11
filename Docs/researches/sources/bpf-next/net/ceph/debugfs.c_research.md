# Research: sources/bpf-next/net/ceph/debugfs.c

Source group: `group-004044-f94745c09129`
Grouped report: `Docs/researches/groups/group-004044-f94745c09129_research.md`

## `sources/bpf-next/net/ceph/debugfs.c`
- Purpose: debugfs surface for libceph client internals under `/sys/kernel/debug/ceph`, exposing monitor state, OSD map/state, active OSD requests, and client options.
- Important symbols: `ceph_debugfs_init/cleanup()`, `ceph_debugfs_client_init/cleanup()`, `monmap_show()`, `osdmap_show()`, `monc_show()`, `osdc_show()`, plus dump helpers for request targets, linger requests, backoffs, snap/object identifiers. `DEFINE_SHOW_ATTRIBUTE(...)` generates the file ops.
- Configuration/dependencies: entire implementation is gated by `CONFIG_DEBUG_FS`; otherwise stubs compile away. Depends on Ceph core structs from `libceph`, `mon_client`, `auth`, red-black trees, seq_file, and debugfs APIs.
- Integration role: per-client debugfs directory name is derived from `fsid` and authenticated `global_id`; files are wired directly to live `ceph_client`, `monc`, and `osdc` state and use the same locks (`monc.mutex`, `osdc.lock`, `osd->lock`) as runtime code.
- Risks: output walks mutable trees and arrays while holding locks, so formatting changes can affect debugging overhead; `debugfs_create_*()` results are not checked for failure; printed state is observational only and may lag between different files.
- Study notes: `dump_hoid()` and `dump_name_escaped()` are useful for understanding Ceph object-key formatting; `osdc_show()` demonstrates the runtime split between normal requests, linger/watch requests, and backoff ranges.
