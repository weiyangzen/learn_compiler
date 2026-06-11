# Research: sources/bpf-next/drivers/staging/media/av7110/Kconfig

Source group: `group-003332-3c7be102bf8b`
Grouped report: `Docs/researches/groups/group-003332-3c7be102bf8b_research.md`

## `sources/bpf-next/drivers/staging/media/av7110/Kconfig`
Purpose: build configuration for the legacy AV7110 full-featured DVB driver and its private `sp8870` frontend dependency. It defines `DVB_AV7110_IR`, `DVB_AV7110`, `DVB_AV7110_OSD`, and conditionally scoped `DVB_SP8870`.

Important configuration: `DVB_AV7110` depends on `DVB_CORE && PCI && I2C && VIDEO_DEV`, selects multiple frontend helpers under `MEDIA_SUBDRV_AUTOSELECT`, and documents required external firmware. Integration role: controls which source files compile and whether OSD/IR/SP8870 codepaths are live.

Risks/study notes: firmware is mandatory at runtime, and `DVB_SP8870` is intentionally scoped under `if DVB_AV7110`, so its availability is not general-purpose.
