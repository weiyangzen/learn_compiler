# Research: sources/bpf-next/arch/riscv/kernel/perf_callchain.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/perf_callchain.c`
- Purpose: perf callchain collection for user and kernel contexts.
- Important symbols: `perf_callchain_user()`, `perf_callchain_kernel()`, helper `fill_callchain()`.
- Dependencies: stack walkers `arch_stack_walk_user()` and `walk_stackframe()`, perf core.
- Integration role: feeds sampled PCs into perf when `PERF_SAMPLE_CALLCHAIN` is requested.
- Risks: user callchains require frame pointers in the program and C library; guest callchains are explicitly unsupported.
- Study notes: comments document the `perf record --call-graph fp` expectation on RISC-V.
