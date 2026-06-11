# Research: sources/bpf-next/fs/netfs/fscache_internal.h

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/fscache_internal.h`
Purpose: tiny FS-Cache-local internal header wrapper that includes the shared netfs `internal.h` and overrides `pr_fmt` to `"FS-Cache: "`. Important symbols/configuration: only `pr_fmt`; no data structures or APIs. Integration role: gives FS-Cache compilation units shared declarations plus a subsystem-specific printk prefix. Study note: this file is purely logging/include glue, so behavior lives elsewhere.
