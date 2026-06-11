# Research: sources/bpf-next/drivers/iio/resolver/Kconfig

Source group: `group-001962-83f562f2aaad`
Grouped report: `Docs/researches/groups/group-001962-83f562f2aaad_research.md`

## `sources/bpf-next/drivers/iio/resolver/Kconfig`
- Purpose: Kconfig menu for resolver/synchro IIO drivers.
- Important symbols/config: `AD2S90`, `AD2S1200`, `AD2S1210`; `AD2S1210` additionally selects `REGMAP`, `IIO_BUFFER`, and `IIO_TRIGGERED_BUFFER`.
- Dependencies/integration: all three depend on `SPI`; AD2S1200 and AD2S1210 also require GPIO support or `COMPILE_TEST`; AD2S1210 needs `COMMON_CLK`.
- Risks/study notes: Kconfig help text is straightforward and maps module names to object files; feature selection shows AD2S1210 is the only buffered/event-style resolver driver in this subset.
