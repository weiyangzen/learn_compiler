# Research: sources/bpf-next/drivers/mfd/sec-irq.c

Source group: `group-002294-219981960cd5`
Grouped report: `Docs/researches/groups/group-002294-219981960cd5_research.md`

## `sources/bpf-next/drivers/mfd/sec-irq.c`
- Purpose: Samsung SxM regmap-IRQ definitions, including chained two-level IRQ handling for S2MPG10/S2MPG11.
- Important symbols/config:
  - Large `regmap_irq` tables enumerate logical PMIC/common interrupts for each supported family.
  - `sec_irq_init_s2mpg1x()` first creates an IRQ chip on the `common` regmap, then chains into a second PMIC IRQ chip using the parent virq for `COMMON_IRQ_PMIC`.
  - `sec_irq_init()` dispatches by `device_type` and falls back to simple one-chip setup for older families.
- Dependencies/integration:
  - S2MPG1x depends on `dev_get_regmap(sec_pmic->dev, "common")`, which is why `sec-acpm.c` attaches that named regmap.
  - Returned `regmap_irq_chip_data` drives child IRQ domains in `sec-common.c`.
- Risks:
  - For `S2DOS05`, `sec_irq_init()` returns `NULL`; callers must tolerate missing IRQ domain.
  - Chained S2MPG1x setup is easy to break because the common and PMIC regmaps/IRQs must both be correctly named and wired.
- Study notes: This file contains the core interrupt topology knowledge for all Samsung families in this subset.
