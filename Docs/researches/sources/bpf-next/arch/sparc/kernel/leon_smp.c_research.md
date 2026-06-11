# Research: sources/bpf-next/arch/sparc/kernel/leon_smp.c

Source group: `group-000889-2b494475b17c`
Grouped report: `Docs/researches/groups/group-000889-2b494475b17c_research.md`

## `sources/bpf-next/arch/sparc/kernel/leon_smp.c`
Purpose: LEON SMP bring-up, IPI transport, cross-call coordination, and per-CPU cache/tlb startup handling. Important symbols are `leon_boot_cpus()`, `leon_boot_one_cpu()`, `leon_cpu_pre_online()`, `leon_ipi_init()`, per-CPU `struct leon_ipi_work`, `leon_cross_call()`, and `leon_init_smp()`. Dependencies include LEON IRQMP registers, trap table patching, `current_set[]`, `cpu_callin_map`, `smp_penguin_ctable`, cache/TLB ops, and generic SMP callbacks like `smp_call_function_interrupt()`. Integration role: architecture backend for CPU startup and IPI delivery on LEON, with a single IRQ multiplexing several IPI classes. Risks/study notes: uses raw shared-memory flags and busy waits for cross-call completion, assumes IRQMP broadcast support for ticker/IPI behavior, and patches trap-table instructions at runtime.
