# Research: sources/bpf-next/include/linux/platform_data/davinci_asp.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/davinci_asp.h`
- Platform data for TI DaVinci McASP audio serial port instances.
- Important symbols: `struct davinci_mcasp_pdata` with DMA offsets/queues, SRAM pool sizing, clocking flags (`enable_channel_combine`, `i2s_accurate_sck`), serializer configuration, TDM slot counts, DMA channels, and mode/version fields. Aliased legacy name: `snd_platform_data`.
- Dependency: `linux/genalloc.h`.
- Integration role: parameterizes the McASP driver with board wiring, DMA plumbing, SRAM usage, and protocol mode details.
- Risks/study notes: the comments highlight behavior changes around channel combining and accurate serial clock generation. Serializer direction arrays and version/mode combinations are likely easy to misconfigure.
