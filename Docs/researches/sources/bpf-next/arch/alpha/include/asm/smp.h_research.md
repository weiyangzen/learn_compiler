# Research: sources/bpf-next/arch/alpha/include/asm/smp.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/smp.h`
Purpose: SMP CPU-ID access, per-CPU Alpha CPUinfo, and IPI hook declarations. Key symbols: `__hard_smp_processor_id()`, `struct cpuinfo_alpha`, `cpu_data`, `arch_send_call_function_*`. Depends on PAL `whami`, `thread_info`, and `irq.h` under SMP. Role: core Alpha SMP metadata and CPU-local state definitions. Risks/study: comment notes hardware `whami` can be bogus beyond 8 bits on Cabrio.
