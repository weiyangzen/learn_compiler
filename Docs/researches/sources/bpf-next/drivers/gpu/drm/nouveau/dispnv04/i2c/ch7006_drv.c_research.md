# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/i2c/ch7006_drv.c

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/i2c/ch7006_drv.c`
- Purpose: DRM/I2C driver glue for the Chrontel CH7006 external TV encoder, including mode validation, programming, detection, properties, and module registration.
- Important symbols/configuration: Encoder ops `ch7006_encoder_*`, I2C driver hooks `ch7006_probe/remove/resume`, `ch7006_encoder_init()`. Module params `ch7006_tv_norm`, `ch7006_scale`, `ch7006_debug` affect defaults and logging.
- Dependencies/integration: Relies on `ch7006_priv.h` helpers/state, `nouveau_i2c_encoder` wrapper model, DRM TV properties, and low-level register programming functions in `ch7006_mode.c`.
- Risks: Property handling is stateful and sometimes rejected unless DPMS is off; mode support is table-driven and intentionally rejects custom timings; probe/resume include undocumented magic write `0x3d <- 0`.
- Study notes: This file is mostly policy and DRM plumbing. The actual timing/register math lives in `ch7006_mode.c`.
