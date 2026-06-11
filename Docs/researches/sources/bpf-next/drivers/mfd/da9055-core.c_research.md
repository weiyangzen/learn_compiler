# Research: sources/bpf-next/drivers/mfd/da9055-core.c

Source group: `group-002289-b70520f02cff`
Grouped report: `Docs/researches/groups/group-002289-b70520f02cff_research.md`

## `sources/bpf-next/drivers/mfd/da9055-core.c`
- Purpose: DA9055 PMIC core with regmap access rules, IRQ topology, MFD child registration, and parent-level init/exit.
- Important symbols/config: `da9055_regmap_config` uses `REGCACHE_MAPLE`; `da9055_irqs[]` exposes 5 logical IRQs via 3 event/mask registers; `da9055_devs[]` registers GPIO, regulators, onkey, RTC, hwmon, and watchdog children with per-child IRQ resources.
- Dependencies/integration: depends on `da9055_group_write()` to clear event registers before enabling `regmap_add_irq_chip()`, and on platform data for optional `.init` and `irq_base`.
- Risks: readable/writeable allowlists are nearly identical and mark status/result registers writable, so correctness depends entirely on hardware semantics; `irq_base` fallback to `-1` means virtual IRQ numbering is dynamic.
- Study notes: unlike DA9052, IRQ chip setup is embedded directly in core init rather than split into a separate source file.
