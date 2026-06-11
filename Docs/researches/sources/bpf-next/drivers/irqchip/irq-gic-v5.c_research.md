# Research: sources/bpf-next/drivers/irqchip/irq-gic-v5.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-gic-v5.c`
- Purpose: core GICv5 irqchip implementation for PPIs, SPIs, LPIs, and per-CPU IPIs, including OF/ACPI bring-up and optional KVM maintenance IRQ wiring.
- Important symbols: global state in `gicv5_global_data`; LPI allocator wrappers `gicv5_alloc_lpi()/free_lpi()`; irq chips `gicv5_ppi_irq_chip`, `gicv5_spi_irq_chip`, `gicv5_lpi_irq_chip`, `gicv5_ipi_irq_chip`; domain ops for PPI/SPI/LPI/IPI; top-level `gicv5_handle_irq()`.
- Dependencies/integration: heavily coupled to `arm-gic-v5.h`, IRS helpers (`gicv5_irs_*`), ITS probing, arm64 sysregs/GIC instructions, cpuhotplug, ACPI MADT/IORT, and vgic glue when `CONFIG_KVM` is enabled.
- Risks/study notes: barrier usage is part of the ABI here, not an optimization detail; many paths assume FEAT_GCIE and correct IRS setup. Study domain translation and hierarchical allocation first, then the IRQ instruction sequences (`CDEN`, `CDDIS`, `CDDI`, `CDAFF`, `CDRCFG`) to understand how Linux maps generic irqchip operations onto GICv5 system instructions.
