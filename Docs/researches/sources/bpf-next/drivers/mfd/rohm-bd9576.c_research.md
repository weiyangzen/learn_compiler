# Research: sources/bpf-next/drivers/mfd/rohm-bd9576.c

Source group: `group-002294-219981960cd5`
Grouped report: `Docs/researches/groups/group-002294-219981960cd5_research.md`

## `sources/bpf-next/drivers/mfd/rohm-bd9576.c`
- Purpose: MFD parent for BD9576/BD9573 PMICs, creating regulator and watchdog children.
- Important symbols/config:
  - `bd9576_regulator_irqs` enumerates only regulator-relevant notifiers.
  - `bd957x_regmap` marks status and interrupt registers volatile.
  - `bd9576_irq_chip` is a 1-register regmap-IRQ controller.
- Dependencies/integration:
  - Variant selection uses `of_device_get_match_data()`.
  - BD9576 can expose IRQ-backed regulator resources; BD9573 intentionally does not.
  - Without usable IRQs, the driver masks all PMIC IRQs and still registers children, but with no IRQ domain.
- Risks:
  - `bd9576_mfd_cells[BD957X_REGULATOR_CELL]` is mutated at probe time to attach resources; that is global mutable state.
  - Comments note “nasty IRQ behaviour”: asserted IRQ lines can persist for the duration of hardware faults.
- Study notes: The interesting design choice is graceful degradation when IRQ wiring is absent or not useful.
