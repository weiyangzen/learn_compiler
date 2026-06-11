# Research: sources/bpf-next/arch/arm64/kernel/perf_callchain.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/perf_callchain.c`
Purpose: arm64 perf callchain collection for user and kernel contexts. Important symbols are `perf_callchain_user()`, `perf_callchain_kernel()`, and helper `callchain_trace()`. Dependencies include generic perf callchain storage APIs and arch stack walkers (`arch_stack_walk*`). Integration role: adapts arm64 unwinding to perf sampling while explicitly refusing guest callchains. Risks are mostly in the underlying walkers; this wrapper intentionally does very little. Study notes: pointer-auth includes matter because unwinding correctness depends on sanitized return addresses elsewhere.
