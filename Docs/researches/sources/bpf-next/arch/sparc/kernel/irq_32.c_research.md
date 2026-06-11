# Research: sources/bpf-next/arch/sparc/kernel/irq_32.c

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/irq_32.c`
Purpose: SPARC32 IRQ core, PSR-based local interrupt masking helpers, virtual IRQ allocation/linking, floppy fast-IRQ support, and platform init dispatch. Important symbols: `arch_local_irq_save/enable/restore`, `irq_table`, `irq_map`, `irq_alloc()`, `irq_link()`, `handler_irq()`, `sparc_floppy_request_irq()`, `init_IRQ()`. Dependencies: generic IRQ core, trap table patching, platform-specific IRQ init for sun4m/sun4d/LEON, optional floppy code paths. Integration role: maps hardware PIL/real IRQ notions into Linux virtual IRQs and drives dispatch from the low-level assembly `handler_irq` entry. Risks/study notes: locking around `irq_table` and `irq_map` is separate; floppy support self-modifies trap tables and assumes a single special interrupt source.
