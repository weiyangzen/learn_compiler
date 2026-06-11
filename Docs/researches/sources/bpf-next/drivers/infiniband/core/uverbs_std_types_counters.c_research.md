# Research: sources/bpf-next/drivers/infiniband/core/uverbs_std_types_counters.c

Source group: `group-001970-fafb697e9dbe`
Grouped report: `Docs/researches/groups/group-001970-fafb697e9dbe_research.md`

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_counters.c`
- Purpose: exposes counter-object create/read/destroy uverbs methods.
- Important symbols: `uverbs_free_counters()` enforces `usecnt == 0`; `UVERBS_METHOD_COUNTERS_CREATE` allocates `ib_counters` and calls `ops.create_counters`; `UVERBS_METHOD_COUNTERS_READ` parses flags, sizes a `u64` output buffer, calls `ops.read_counters`, then copies results back.
- Dependencies/config: depends on `ib_device` ops `create_counters`, `read_counters`, `destroy_counters`; allowed read flag mask is `IB_UVERBS_READ_COUNTERS_PREFER_CACHED`.
- Integration role: standard object tree for devices implementing hardware/software counters.
- Risks: read path rejects reads when `usecnt == 0`, so object semantics assume something external pins the counter before use; output element count is derived from user buffer length, so ABI consumers must size buffers correctly.
- Study notes: a compact example of the standard uverbs pattern: validate capability, allocate kernel object, call driver op, then respond via `uverbs_copy_to()`.
