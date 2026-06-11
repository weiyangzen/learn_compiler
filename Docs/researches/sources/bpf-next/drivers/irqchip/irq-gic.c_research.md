# Research: sources/bpf-next/drivers/irqchip/irq-gic.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-gic.c`
- Purpose: classic ARM GICv1/v2 driver, including primary and cascaded instances, EOImode1 handling, SMP/IPI support, OF/ACPI init, and PM save/restore.
- Important symbols: `gic_chip_data`, `gic_chip`/`gic_chip_mode1`, `gic_handle_irq()`, `gic_init_bases()`, `gic_of_init()`, and the various PM helpers (`gic_dist_save/restore`, `gic_cpu_save/restore`).
- Dependencies/integration: relies on `irq-gic-common.h`, OF/ACPI parsing, KVM VGIC setup, static keys for quirks (`supports_deactivate_key`, `needs_rmw_access`, `frankengic_key`), and per-CPU SGI/IPI handling.
- Risks/study notes: this file contains a lot of legacy compatibility logic: aliased CPU interfaces, non-banked “franken-GIC” support, byte-write interconnect workarounds, and split EOI/Deactivate detection. If researching behavior, separate “normal GICv2 fast path” from the quirk and PM code first.
