# Research: sources/bpf-next/drivers/staging/greybus/Kconfig

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/greybus/Kconfig`
- Purpose: build-time feature matrix for Greybus staging drivers.
- Important symbols/config: per-class `CONFIG_GREYBUS_*` entries, `menuconfig GREYBUS_BRIDGED_PHY`, and dependency chains like `GREYBUS_AUDIO_APB_CODEC -> GREYBUS_AUDIO`.
- Dependencies/integration: controls which modules in `drivers/staging/greybus/Makefile` are compiled; many entries depend on subsystem configs such as `SND_SOC`, `SPI`, `USB`, `MMC`, `TTY`.
- Risks: help text has copy/paste mistakes, e.g. `GREYBUS_LOOPBACK` says it is for Debug Log and claims module `gb-log.ko`. `GREYBUS_CAMERA` is explicitly `BROKEN`.
- Study notes: audio is split into protocol/manager pieces under `GREYBUS_AUDIO` plus the separate APBridge codec driver under `GREYBUS_AUDIO_APB_CODEC`.
