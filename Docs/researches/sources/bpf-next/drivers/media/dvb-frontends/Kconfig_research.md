# Research: sources/bpf-next/drivers/media/dvb-frontends/Kconfig

Source group: `group-002106-f2788ee1dbd3`
Grouped report: `Docs/researches/groups/group-002106-f2788ee1dbd3_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/Kconfig`
- Purpose: top-level Kconfig menu for DVB frontend drivers under `MEDIA_DIGITAL_TV_SUPPORT`, grouping demods, tuners, SEC controllers, CI controllers, and a dummy test frontend.
- Important configuration patterns: almost every symbol is `tristate`, depends on `DVB_CORE` plus bus/features like `I2C`, `I2C_MUX`, `VIDEO_DEV`, `USB`, `MEDIA_SDR_SUPPORT`; many default to `m` when `!MEDIA_SUBDRV_AUTOSELECT`.
- Dependency wiring: some entries `select REGMAP_I2C`, `REGMAP`, `VIDEOBUF2_VMALLOC`, `FW_LOADER`, or helper symbols like `DVB_AU8522`; nested `source` includes pull in subdirectories (`cxd2880`, `drx39xyj`).
- Integration role: this file defines the build-time surface that the `Makefile` consumes via `CONFIG_DVB_*` names; comments also encode firmware/runtime expectations for several drivers.
- Risks: several help texts document mandatory external firmware, but Kconfig does not enforce presence; some hidden helper configs (`DVB_AS102_FE`, `DVB_GP8PSK_FE`) are auto-derived and easy to miss during dependency tracing.
- Study notes: treat this as the authoritative map from feature name to object/module symbol and kernel prerequisites.
