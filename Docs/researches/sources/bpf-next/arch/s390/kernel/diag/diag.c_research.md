# Research: sources/bpf-next/arch/s390/kernel/diag/diag.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/diag/diag.c`
- Central diagnose support file: maintains per-CPU DIAG usage counters and debugfs reporting, exposes trace hooks, and wraps several DIAG calls (0x0c, 0x14, 0x204, 0x210, 0x8c, 0x224, 0x26c, 0x49c) with s390-specific address handling.
- Important symbols are `diag_map`, `diag_stat_inc()`, `diag_amode31_ops`, and the various wrapper functions; dependencies include amode31 stubs, tracing, debugfs, and virtual/physical translation helpers. Study note: some calls require temporary 31-bit-addressable buffers or explicit virt-to-phys translation before issuing the DIAG.
