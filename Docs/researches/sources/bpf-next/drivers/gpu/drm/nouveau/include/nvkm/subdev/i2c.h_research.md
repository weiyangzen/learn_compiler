# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/i2c.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/i2c.h`
I2C/AUX subdevice and helpers. `nvkm_i2c_bus` and `nvkm_i2c_aux` model bus/AUX channels with mutexes, adapters, enable state, and transfer hooks; `nvkm_i2c` owns lists and event bits; inline helpers implement common register reads/writes and AUX transfers. Integration role is display/DDC/AUX and miscellaneous external-chip communication. Risks are bus arbitration and retry/error handling.
