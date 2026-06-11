# Research: sources/bpf-next/drivers/irqchip/irq-riscv-aplic-main.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-riscv-aplic-main.c`
- Purpose: Common APLIC core: hardware init, type programming, suspend/resume state save/restore, PM-domain integration, and mode selection between direct and MSI.
- Important symbols: `aplic_restore_states()` restores `DOMAINCFG`, optional MSI config, `SOURCECFG`, `TARGET`, and enable state; `aplic_irq_set_type()` writes source mode into `SOURCECFG`; `aplic_setup_priv()` parses firmware data, counts sources/IDCs, resets hardware, and registers PM handling; `aplic_probe()` chooses direct vs MSI mode.
- Dependencies/config: OF/ACPI source counting, syscore ops, generic PM domain notifiers, runtime PM, mode-specific setup functions.
- Integration role: every APLIC instance passes through this layer before either `aplic_direct_setup()` or `aplic_msi_setup()`, so it owns shared state and persistence logic.
- Risks: restore ordering is important because target/enable bits are meaningless while a source is inactive; APLIC source IDs are 1-based, so loops mix `0..nr_irqs-1` and `1..nr_irqs` carefully; PM notifier path only attaches for OF devices with a PM domain.
- Study notes: this is the best file to read first for APLIC overall behavior; the other APLIC files mostly specialize delivery and irqdomain semantics.
