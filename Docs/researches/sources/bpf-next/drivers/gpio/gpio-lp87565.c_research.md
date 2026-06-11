# Research: sources/bpf-next/drivers/gpio/gpio-lp87565.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-lp87565.c`
- Purpose: GPIO driver for three LP87565 PMIC pins with configurable direction and drive type.
- Important symbols/configuration: values come from `LP87565_REG_GPIO_IN/OUT/CONFIG`; request forces `PIN_FUNCTION` bits so GPIO mode wins over EN1/2/3 alternate functions; `set_config()` maps open-drain/push-pull to OD bits using `__ffs(LP87565_GPIO1_OD)`.
- Dependencies/integration: platform driver `lp87565-q1-gpio` under LP87565 MFD, using parent regmap.
- Risks/study notes: request only accepts offsets 0..2 and fails otherwise; direction state is read live from hardware, unlike some other PMIC drivers here; muxing side effect is per-request.
