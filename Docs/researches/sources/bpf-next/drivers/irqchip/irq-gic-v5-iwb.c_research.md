# Research: sources/bpf-next/drivers/irqchip/irq-gic-v5-iwb.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-gic-v5-iwb.c`
- Purpose: GICv5 IWB driver that exposes wired interrupt inputs as a fixed-message MSI domain.
- Important symbols: `gicv5_iwb_chip_data`, `__gicv5_iwb_set_wire_enable()`, `gicv5_iwb_set_type()`, and `iwb_msi_template`. The chip controls wire enable state and trigger mode but delegates most IRQ semantics to the parent.
- Dependencies/integration: uses GICv5 MMIO register definitions, `gicv5_wait_for_op_atomic()`, and the MSI template/domain framework with `DOMAIN_BUS_WIRED_TO_MSI`. Probe is a platform driver with OF and ACPI match tables.
- Risks/study notes: firmware must already enable the IWB block or probe fails; `gicv5_iwb_write_msi_msg()` is intentionally empty because allocations use fixed message data; translation assumes OF or ACPI fwspecs only. Good file to study for “wired-to-MSI bridge” patterns.
