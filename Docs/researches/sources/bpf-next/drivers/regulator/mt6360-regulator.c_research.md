# Research: sources/bpf-next/drivers/regulator/mt6360-regulator.c

Source group: `group-003128-f697b3977e99`
Grouped report: `Docs/researches/groups/group-003128-f697b3977e99_research.md`

## `sources/bpf-next/drivers/regulator/mt6360-regulator.c`
- Purpose: regulator driver for MT6360, covering two bucks and six LDOs with mode control, status reporting, linear voltage ranges, and named fault IRQs.
- Important symbols: `struct mt6360_regulator_desc` wraps `regulator_desc` with mode/state registers plus an IRQ table; `MT6360_REGULATOR_DESC(...)` builds each regulator entry in `mt6360_regulator_descs[]`; `buck*_irq_tbls` and `ldo*_irq_tbls` map PMIC IRQ names to notifier handlers.
- Voltage/mode model: bucks use `buck_vout_ranges`; LDOs use three different `linear_range` tables; `mt6360_regulator_set_mode()` maps Linux `NORMAL/IDLE/STANDBY` to `MT6360_OPMODE_*`; `mt6360_regulator_get_status()` reads a dedicated state bit instead of enable state.
- Dependencies/integration: platform child of an MFD device; obtains parent `regmap` with `dev_get_regmap()`, registers each regulator, then binds per-regulator IRQs using `platform_get_irq_byname()`. DT match names are `"buck1"`, `"ldo6"`, etc., under a singular `"regulator"` container.
- Risks: IRQ registration is mandatory per descriptor and will fail probe if any named IRQ is missing; `config.driver_data` points to the shared `mt6360_regulator_data`, but mode/status helpers cast `rdev->desc` instead, so the design assumes descriptors remain static and authoritative.
- Study notes: this file is a compact example of descriptor-wrapping plus notifier-only fault signaling; there is no custom enable path, only custom mode/status/IRQ logic.
