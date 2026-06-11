# Research: sources/bpf-next/arch/alpha/kernel/irq_pyxis.c

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/irq_pyxis.c`
Purpose: PYXIS/CIA-family interrupt controller support for PCI interrupts beyond the ISA cascade.
Important symbols: `cached_irq_mask`, `pyxis_update_irq_hw`, `pyxis_enable_irq`, `pyxis_disable_irq`, `pyxis_mask_and_ack_irq`, `pyxis_device_interrupt`, `init_pyxis_irqs`.
Dependencies/integration: writes PYXIS interrupt mask/request MMIO registers and chains ISA interrupts through `isa_device_interrupt` when bit 7 is set.
Risks/study notes: unlike i8259, mask bits are true-for-enabled here; ack sequence depends on ordered writes and explicit barriers.
