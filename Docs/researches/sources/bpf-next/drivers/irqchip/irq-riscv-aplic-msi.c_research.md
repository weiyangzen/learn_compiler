# Research: sources/bpf-next/drivers/irqchip/irq-riscv-aplic-msi.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-riscv-aplic-msi.c`
- Purpose: RISC-V APLIC MSI-mode backend, forwarding wired interrupt sources into IMSIC MSIs.
- Important symbols: `aplic_msi_irq_retrigger_level()` implements the AIA-required `SETIPNUM_LE` retrigger for level interrupts; `aplic_msi_write_msg()` translates Linux MSI messages into APLIC `TARGET` register fields; `aplic_msi_setup()` derives `LHXS/LHXW/HHXW/HHXS/base_ppn` from global IMSIC config and creates a device MSI domain.
- Dependencies/config: IMSIC global config APIs, MSI domain template helpers, parent device MSI domain availability, OF/ACPI MSI-domain configuration, common APLIC core helpers.
- Integration role: turns an APLIC device into a wired-to-MSI interrupt controller whose downstream Linux IRQs are serviced through IMSIC.
- Risks: address decoding in `aplic_msi_write_msg()` assumes the parent MSI controller is IMSIC; level-triggered semantics depend on correct retrigger-on-EOI behavior; zero MSI messages simply clear routing by writing `0` to target.
- Study notes: the most non-obvious part is how IMSIC MSI address fields are reverse-decoded back into APLIC hart/guest indexes.
