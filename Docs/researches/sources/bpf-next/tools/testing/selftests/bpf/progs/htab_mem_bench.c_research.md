# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/htab_mem_bench.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/htab_mem_bench.c`
Purpose: hash-map memory/operation benchmark using batched overwrite/add/delete loops keyed by CPU/thread count. Important symbols are map `htab`, `zeroed_value[4096]`, globals `nr_thread`, `op_cnt`, helper callbacks `overwrite_htab()`, `newwrite_htab()`, `del_htab()`, and four syscall/tracepoint entrypoints; integration is performance-oriented rather than correctness-heavy, with study notes on `BPF_F_NO_PREALLOC` and per-CPU sharding of key space.
