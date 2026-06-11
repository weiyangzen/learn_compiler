# Research: sources/bpf-next/drivers/regulator/mt6370-regulator.c

Source group: `group-003128-f697b3977e99`
Grouped report: `Docs/researches/groups/group-003128-f697b3977e99_research.md`

## `sources/bpf-next/drivers/regulator/mt6370-regulator.c`
- Purpose: MT6370 regulator driver for a DSV boost rail, positive/negative display bias outputs, and a vibrator LDO, with error-flag reporting and optional external enable GPIO control for DSV outputs.
- Important symbols: `struct mt6370_priv` owns `regmap`, registered `rdev`s, and `use_external_ctrl`; regulator descriptors in `mt6370_regulator_descs[]` define voltage ranges, ramp tables, bypass/active-discharge bits, and DT parse callbacks.
- Custom behavior: `mt6370_get_error_flags()` interprets different event bits depending on regulator ID; `mt6370_of_parse_cb()` looks for an `"enable"` GPIO and flips DB external-control mode only when all DSV rails are using external control; IRQ handlers map short-circuit/current faults to regulator notifier events.
- Dependencies/integration: child of an MFD-like parent exposing a `regmap`; probe registers all regulators, stores each `rdev`, then binds named platform IRQs such as `"db_vpos_scp"` and `"ldo_oc"`.
- Risks: DSV external-control behavior depends on parse order and both DSV rails participating; `cfg.regmap` is not set explicitly during registration, so integration relies on regulator-core/device-side regmap discovery conventions rather than an explicit handoff.
- Study notes: compared with other MediaTek drivers this one is small and IRQ-centric. The interesting pieces are DT-driven external enable semantics and the per-rail error-flag translation.
