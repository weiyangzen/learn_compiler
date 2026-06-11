# Research: sources/bpf-next/drivers/media/cec/i2c/Kconfig

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/media/cec/i2c/Kconfig`
- Purpose: exposes I2C-backed CEC controller drivers.
- Important symbols/config: `CEC_CH7322` and `CEC_NXP_TDA9950`.
- Dependencies/integration: both require `I2C`; CH7322 selects regmap support and `CEC_CORE`; TDA9950 selects `CEC_NOTIFIER` and `CEC_CORE`, and defaults on with `DRM_I2C_NXP_TDA998X`.
- Risks/study notes: driver selection pulls in CEC core implicitly; TDA9950’s default can surprise builds that already enable the matching DRM encoder.
