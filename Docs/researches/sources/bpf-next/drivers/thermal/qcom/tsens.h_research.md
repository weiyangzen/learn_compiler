# Research: sources/bpf-next/drivers/thermal/qcom/tsens.h

Source group: `group-003365-f604293d7500`
Grouped report: `Docs/researches/groups/group-003365-f604293d7500_research.md`

## `sources/bpf-next/drivers/thermal/qcom/tsens.h`
- Purpose: shared TSENS ABI/header for constants, enums, regfield indexing, per-platform descriptors, and calibration-format structures.
- Important symbols/configuration: calibration modes (`NO_PT_CALIB`, `ONE_PT_CALIB*`, `TWO_PT_CALIB*`), `enum tsens_ver`, `enum tsens_irq_type`, `struct tsens_sensor`, `struct tsens_ops`, `struct tsens_features`, `struct tsens_plat_data`, `enum regfield_ids`, and regfield-generation macros.
- Dependencies/integration: consumed by all Qualcomm TSENS source files; its `enum regfield_ids` ordering is coupled to `init_common()` allocation loops in `tsens.c`.
- Risks/study notes: `feat` in `tsens_plat_data` is mutable rather than `const`, which matches the visible mutation in `tsens.c`; the huge `enum regfield_ids` is effectively an internal ABI, so reordering it would silently break field allocation/index arithmetic.
