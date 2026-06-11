# Research: sources/bpf-next/drivers/input/misc/drv260x.c

Source group: `group-002022-9091d7452fe9`
Grouped report: `Docs/researches/groups/group-002022-9091d7452fe9_research.md`

## `sources/bpf-next/drivers/input/misc/drv260x.c`
- Purpose/flow: TI DRV260x I2C haptics driver exposing memless `FF_RUMBLE`; workqueue powers the chip via GPIO/regulator, switches to real-time playback, and writes amplitude, while init performs either autocalibration or no-cal startup patches depending on configured mode.
- Key symbols/config/deps/study: `struct drv260x_data`, `drv260x_init()`, reg-sequence tables for LRA/ERM calibration, and device properties `mode`, `library-sel`, `vib-rated-mv`, `vib-overdrive-mv` drive configuration; it depends on `regmap`, `regulator`, optional enable GPIO, and input FF. Risk/study note: `drv260x_haptics_play()` overwrites `haptics->mode` with `DRV260X_LRA_NO_CAL_MODE`, so the meaning of the mode field after probe is worth tracing carefully.
