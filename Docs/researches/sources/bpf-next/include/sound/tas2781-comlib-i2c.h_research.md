# Research: sources/bpf-next/include/sound/tas2781-comlib-i2c.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/tas2781-comlib-i2c.h`
Purpose: I2C-side helper API for the TAS2563/TAS2781 common library. It exposes lifecycle, reset, init, channel switching, register-update, and mixer-volume helper prototypes around `tasdevice_priv`; dependencies are on types defined elsewhere in the TAS stack and ALSA controls. Study note: this header is glue between transport-specific code and the shared TAS device core.
