# Research: sources/bpf-next/drivers/mfd/rohm-bd96801.c

Source group: `group-002294-219981960cd5`
Grouped report: `Docs/researches/groups/group-002294-219981960cd5_research.md`

## `sources/bpf-next/drivers/mfd/rohm-bd96801.c`
- Purpose: MFD parent for BD96801/BD96802/BD96805/BD96806 scalable PMICs, with separate watchdog and regulator children and two physical interrupt lines (`INTB`, `ERRB`).
- Important symbols/config:
  - `struct bd968xx` packages per-variant tables: resources, irq chips, regmap config, cells, and unlock register/value.
  - Large `*_reg_errb_irqs` / `*_reg_intb_irqs` arrays define child-visible named IRQ resources.
  - `bd96801_irq_chip_errb/intb` and `bd96802_irq_chip_errb/intb` model two independent regmap-IRQ domains sharing one main status register.
  - Probe unlocks the PMIC early with `regmap_write(ddata->unlock_reg, ddata->unlock_val)`.
- Dependencies/integration:
  - Requires named firmware-node IRQs: `intb` mandatory, `errb` optional.
  - MFD core can only pass one IRQ domain, so this driver manually maps virqs with `irq_create_mapping()` and injects the mapped numbers into child resources.
  - Early init via `subsys_initcall()` lets consumer devices boot sooner.
- Risks:
  - Heavy mutation of static `ddata->cells[...]` resource pointers at probe time; multi-instance concurrency would deserve scrutiny.
  - The file itself documents that shared `main_status` bits for `INTB` and `ERRB` are “a bit hairy”.
  - Visible table oddity: `bd96802_reg_errb_irqs` names `drmoserr2` with `BD96802_DRMOS1_ERR_STAT`, which looks like a copy/paste hazard.
- Study notes: The core idea is not register access but IRQ plumbing around two domains and pre-mapped child resources.
