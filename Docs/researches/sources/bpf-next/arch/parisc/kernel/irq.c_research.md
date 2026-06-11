# Research: sources/bpf-next/arch/parisc/kernel/irq.c

Source group: `group-000803-713d0744f79e`
Grouped report: `Docs/researches/groups/group-000803-713d0744f79e_research.md`

## `sources/bpf-next/arch/parisc/kernel/irq.c`
- Purpose: PA-RISC CPU interrupt controller backend, IRQ allocation/affinity helpers, `/proc/interrupts` reporting, and optional IRQ-stack execution.
- Important symbols/config: `cpu_eiem` is the global enable mask mirrored into hardware EIEM; `local_ack_eiem` is a per-CPU in-progress mask preventing reentry between `ack` and `eoi`; `cpu_interrupt_type` defines the irq_chip; `txn_alloc_irq()`, `txn_alloc_addr()`, and `txn_alloc_data()` expose IRQ transaction tuples to device-side interrupt routing code; `do_cpu_irq_mask()` is the external-interrupt dispatch entry from assembly.
- Dependencies: uses PA-RISC control registers (`mfctl(23)`, `mtctl(...,23)`, `set_eiem()`), SMP NOP IPIs, generic IRQ core, and optional `CONFIG_IRQSTACKS` / `CONFIG_SOFTIRQ_ON_OWN_STACK`.
- Integration role: maps external interrupt bits to Linux virtual IRQs, manages per-CPU/per-device IRQ semantics, and enforces affinity/redirect logic before calling `generic_handle_irq()`.
- Risks/study notes: big-endian bit numbering is encoded in `EIEM_MASK`; dispatch picks the highest-priority pending bit via `fls_long`; IRQ-stack recursion is serialized with `ldcw`; stack overflow diagnostics only cover kernel/IRQ stacks and can panic; masking semantics rely on all CPUs refreshing EIEM after interrupts or NOP IPIs.
