# Research: sources/bpf-next/arch/arm/kernel/perf_callchain.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/perf_callchain.c`
- Purpose: collects user and kernel callchains for perf sampling.
- Important symbols/config: packed `struct frame_tail`, `user_backtrace()`, `perf_callchain_user()`, `callchain_trace()`, `perf_callchain_kernel()`.
- Dependencies: `pt_regs`, user access helpers, ARM stack unwinder via `walk_stackframe()`.
- Integration role: user path walks frame-pointer-linked user stacks; kernel path delegates to arch stackframe walker and stores PCs in perf callchain buffers.
- Risks: user unwinding assumes valid frame pointers and aligned/progressing frames; kernel/user coverage is limited to available unwind metadata/frame chains.
- Study notes: user path stores current `ARM_pc` first, then reads frame tails using `__copy_from_user_inatomic()` with pagefaults disabled.
