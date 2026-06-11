# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/perfbuf_bench.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/perfbuf_bench.c`
Purpose: perf buffer throughput benchmark. `bench_perfbuf()` emits `batch_cnt` copies of `sample_val` to `perfbuf` on `sys_getpgid` fentry and increments aligned `dropped` on output failure. Study note: there is no correctness logic beyond aggregate drop counting; the alignment hints indicate contention/false-sharing awareness.
