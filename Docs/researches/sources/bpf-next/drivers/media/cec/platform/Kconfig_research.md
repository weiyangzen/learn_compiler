# Research: sources/bpf-next/drivers/media/cec/platform/Kconfig

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/media/cec/platform/Kconfig`
- Purpose: configuration menu for platform/SoC/backplane CEC drivers.
- Important symbols/config: `CEC_CROS_EC`, `CEC_MESON_AO`, `CEC_MESON_G12A_AO`, `CEC_GPIO`, `CEC_SAMSUNG_S5P`, `CEC_STI`, `CEC_STM32`, `CEC_TEGRA`, `CEC_SECO`, and `CEC_SECO_RC`.
- Dependencies/integration: selects `CEC_CORE` for all drivers, often `CEC_NOTIFIER`; `CEC_GPIO` additionally selects `CEC_PIN` and GPIO support.
- Risks/study notes: many entries are `ARCH_* || COMPILE_TEST`, so build coverage can extend beyond native platforms; `CEC_GPIO` depends on preemption or test builds because software timing is sensitive.
