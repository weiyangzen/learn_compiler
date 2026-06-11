# Research: sources/bpf-next/drivers/irqchip/irq-riscv-imsic-early.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-riscv-imsic-early.c`
- Purpose: Early boot setup for RISC-V IMSIC local interrupt delivery and optional IPI multiplexing, before the later platform MSI domain probe.
- Important symbols: `imsic_noipi` early param disables IMSIC-based IPIs; `imsic_handle_irq()` drains `CSR_TOPEI`, handles the reserved IPI ID, and dispatches mapped Linux IRQs; `imsic_starting_cpu()` enables parent external IRQ and local delivery; `imsic_early_probe()` attaches the chained parent handler and CPU hotplug hooks.
- Dependencies/config: early DT/ACPI declarations, CPU PM notifier, per-CPU state from `imsic_setup_state()`, parent external IRQ from `riscv-intc`, optional SMP IPI mux.
- Integration role: provides local interrupt-file bring-up and IPI functionality before the full MSI irqdomain exists.
- Risks: MSI platform setup can fail later while early IPI support still works, so functionality is intentionally split; `imsic_parent_irq` is single-instance global; TOPEI local IDs greater than `nr_ids` are only warned and skipped.
- Study notes: keep the split in mind: early file handles local delivery/IPIs, later platform file handles MSI domains.
