# Research: sources/bpf-next/drivers/media/tuners/Kconfig

Source group: `group-002238-efd4c5540893`
Grouped report: `Docs/researches/groups/group-002238-efd4c5540893_research.md`

## `sources/bpf-next/drivers/media/tuners/Kconfig`
- Purpose: Kconfig menu for media tuner drivers and the umbrella `MEDIA_TUNER` symbol.
- Important symbols/configuration: `MEDIA_TUNER` depends on media support plus `I2C`; it auto-selects several tuner subdrivers when `MEDIA_SUBDRV_AUTOSELECT` is enabled. Each concrete tuner has its own `config MEDIA_TUNER_*` tristate, dependencies, and occasional `select` edges (`REGMAP_I2C`, `BITREVERSE`, related tuner combos).
- Dependencies: global media subsystem Kconfig symbols such as `MEDIA_SUPPORT`, `VIDEO_DEV`, `SPI`, `I2C`, `MEDIA_HIDE_ANCILLARY_SUBDRV`.
- Integration role: build-time gatekeeper controlling which tuner objects from `drivers/media/tuners/Makefile` are compiled and whether attach stubs resolve to real implementations.
- Risks: auto-selected ancillary drivers may appear without explicit user selection; combo tuners (`TDA8290`) pull in additional subdrivers.
- Study notes: for any tuner file below, start here to confirm compile dependencies and whether it expects I2C, SPI, or VIDEO_DEV control support.
