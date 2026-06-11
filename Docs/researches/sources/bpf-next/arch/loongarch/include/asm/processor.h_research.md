# Research: sources/bpf-next/arch/loongarch/include/asm/processor.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/processor.h`
- Purpose/keys: task size constants, FP register representations, `thread_struct`, initial thread state, stack-top policy, `start_thread()`, saved-register helpers, and prefetch builtin exposure.
- Deps/role: defines per-thread architectural state for scheduler, signal, ptrace, FPU/LBT save-restore, breakpoints, and VDSO metadata.
- Risks/notes: `thread_struct` layout is assembly-coupled via generated offsets; conditional copying of FPU/LBT state at fork makes ordering and alignment deliberate.
