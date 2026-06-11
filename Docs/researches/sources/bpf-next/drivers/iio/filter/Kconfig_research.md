# Research: sources/bpf-next/drivers/iio/filter/Kconfig

Source group: `group-001944-d1a8052126d5`
Grouped report: `Docs/researches/groups/group-001944-d1a8052126d5_research.md`

## `sources/bpf-next/drivers/iio/filter/Kconfig`
Single-entry Kconfig menu for filter drivers, currently exposing `ADMV8818` with `SPI && COMMON_CLK && 64BIT` dependencies and `REGMAP_SPI` selection. It primarily defines the build-time contract for the ADMV8818 driver and signals that clock integration is required for auto-tuning support.
