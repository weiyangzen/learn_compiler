# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/l4lb_all.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/l4lb_all.c`
Purpose: functional test for the L4 load balancer sample objects across inline, noinline, and noinline-dynptr builds. Important symbols are the VIP/real/stats map setup, `test_l4lb()`, expected redirect return `7`, `MAGIC_VAL` rewrite verification, and per-CPU stats aggregation. Dependencies: external BPF object files (`test_l4lb*.bpf.o`), network helper packet fixtures, and map names `vip_map`, `ch_rings`, `reals`, `stats`. Risks/study notes: this validates object variants against the same oracle, making it useful for comparing compiler/codegen-sensitive implementations.
