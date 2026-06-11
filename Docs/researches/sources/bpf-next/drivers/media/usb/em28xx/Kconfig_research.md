# Research: sources/bpf-next/drivers/media/usb/em28xx/Kconfig

Source group: `group-002252-d77760225504`
Grouped report: `Docs/researches/groups/group-002252-d77760225504_research.md`

## `sources/bpf-next/drivers/media/usb/em28xx/Kconfig`
- Purpose: Kconfig entrypoint for Empia EM28xx USB support, split into core, V4L2, ALSA, DVB, and RC submodules.
- Important configuration: `VIDEO_EM28XX` is the base tristate; `VIDEO_EM28XX_V4L2`, `VIDEO_EM28XX_ALSA`, `VIDEO_EM28XX_DVB`, and `VIDEO_EM28XX_RC` layer optional functionality with dependencies on `VIDEO_DEV`, `I2C`, `SND`, `DVB_CORE`, and `RC_CORE`.
- Dependency model: the DVB option auto-selects a wide set of frontend/tuner drivers under `MEDIA_SUBDRV_AUTOSELECT`; RC support defaults to the base driver and includes a mixed-module dependency guard `!(RC_CORE=m && VIDEO_EM28XX=y)`.
- Integration role: build-time feature selection for a different USB media stack (`em28xx`), not the `dvb-usb` library above.
- Risk/study note: the many `select` statements mean enabling `VIDEO_EM28XX_DVB` can pull in a large transitive frontend set; this matters for kernel size and subsystem coupling.
