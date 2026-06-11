# Research: sources/bpf-next/drivers/mfd/sec-core.h

Source group: `group-002294-219981960cd5`
Grouped report: `Docs/researches/groups/group-002294-219981960cd5_research.md`

## `sources/bpf-next/drivers/mfd/sec-core.h`
- Purpose: Internal header for Samsung SxM core code.
- Important symbols/config:
  - Declares shared PM ops `sec_pmic_pm_ops`, entry points `sec_pmic_probe()` / `sec_pmic_shutdown()`, and IRQ initializer `sec_irq_init()`.
- Dependencies/integration:
  - Used by `sec-common.c`, `sec-i2c.c`, `sec-acpm.c`, and `sec-irq.c`.
- Risks:
  - No local type definitions; it assumes external Samsung MFD headers provide `struct sec_pmic_dev`.
- Study notes: Thin internal API boundary between transport, shared core, and IRQ code.
