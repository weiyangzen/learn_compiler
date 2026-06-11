# Research: sources/bpf-next/arch/loongarch/kernel/relocate_kernel.S

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/relocate_kernel.S`
Purpose: runtime relocation stub used by kexec to copy source pages to destination pages and then jump to the new kernel. Important symbols are `relocate_new_kernel`, `kexec_smp_wait`, and size symbol `relocate_new_kernel_size`; the main loop interprets `IND_DESTINATION`, `IND_INDIRECTION`, `IND_DONE`, and `IND_SOURCE` tagged entries. Dependencies include generic kexec page-list encoding, cache/barrier instructions, and mailbox IOCSR for SMP secondary spin-wait. Integration role: machine_kexec-staged code copied into a safe executable buffer and run with interrupts quiesced. Risks/study notes: copy is word-by-word and assumes tagged page-list semantics are already virtualized/translated by `machine_kexec`; SMP wait path polls mailbox state with a crude delay loop.
