# Research: sources/bpf-next/drivers/block/zram/zcomp.h

Source group: `group-001070-f6bc5fc3ca24`
Grouped report: `Docs/researches/groups/group-001070-f6bc5fc3ca24_research.md`

## `sources/bpf-next/drivers/block/zram/zcomp.h`
Purpose: interface contract between zram’s generic compression layer and backend implementations. Important symbols: `struct zcomp_params` for immutable per-compressor tuning/shared driver data, `struct zcomp_ctx` and `struct zcomp_strm` for mutable per-CPU execution state, `struct zcomp_req` request envelope, `struct zcomp_ops` backend vtable, and the public API declarations for stream acquisition and compression. Dependencies/integration: includes only `linux/mutex.h`, keeping the ABI surface minimal for backend files and `zcomp.c`.

Risks/study notes: the header encodes the key separation of lifetimes: shared params versus per-context scratch state. Backend authors must honor that split, especially if storing prepared dictionaries in `drv_data`. `ZCOMP_PARAM_NOT_SET` is the sentinel every backend uses to apply defaults lazily.
