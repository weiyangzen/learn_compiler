# Research: sources/bpf-next/arch/x86/kernel/trace.c

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/trace.c`
- Purpose: OSNOISE tracer registration glue for x86/APIC interrupt tracepoints.
- Important symbols/config: `osnoise_arch_register()`, `osnoise_arch_unregister()`; only built for `CONFIG_OSNOISE_TRACER && CONFIG_X86_LOCAL_APIC`, with additional optional tracepoints under `CONFIG_SMP`, `CONFIG_IRQ_WORK`, thermal/MCE configs.
- Dependencies: irq-vector tracepoints from `asm/trace/irq_vectors.h`, osnoise tracing callbacks.
- Integration role: maps x86 interrupt entry/exit tracepoints into generic osnoise IRQ accounting.
- Risks/study notes: registration unwind is manual and order-sensitive; compile-time feature matrix changes which labels/unregister paths are valid, so maintenance errors here are easy.
