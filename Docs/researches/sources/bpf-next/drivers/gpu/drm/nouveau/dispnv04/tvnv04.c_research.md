# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/tvnv04.c

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/tvnv04.c`
- Purpose: NV04 path for external TV encoders, primarily CH7006, integrating DRM encoder lifecycle with I2C slave control and TV-specific PLL/DAC binding.
- Important symbols/configuration: `nv04_tv_encoder_info[]` describes probed CH7006 config; main hooks are `nv04_tv_identify()`, `nv04_tv_dpms()`, `nv04_tv_prepare()`, `nv04_tv_mode_set()`, `nv04_tv_commit()`, `nv04_tv_create()`.
- Dependencies/integration: Combines DFP disable/bind logic with TV DAC PLL selection, and delegates detection/mode/property handling to `nouveau_i2c_encoder` slave functions.
- Risks: State is split between local CRTC/RAMDAC programming and slave-encoder programming; external encoder presence is probed dynamically, so failure paths matter.
- Study notes: Compared with `tvnv17.c`, this path is simpler because the real TV timing work is pushed into the external CH7006 device.
