# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/pad.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/pad.c`
- Purpose: generic pad arbitration and mode-switching layer shared by I2C and AUX buses.
- Important symbols/config: `nvkm_i2c_pad_mode[_locked]()`, `acquire()/release()`, init/fini/del/ctor/new helpers.
- Dependencies: mutexes and optional backend `.mode()` callback.
- Integration role: serializes ownership of a physical hybrid pad between I2C and AUX consumers.
- Risks: `nvkm_i2c_pad_release()` only re-applies mode when already `OFF`, which looks counterintuitive and merits inspection; incorrect mode state causes `-EBUSY` at higher layers.
- Study notes: pad state is the locking pivot for both `bus.c` and `auxch.c`.
