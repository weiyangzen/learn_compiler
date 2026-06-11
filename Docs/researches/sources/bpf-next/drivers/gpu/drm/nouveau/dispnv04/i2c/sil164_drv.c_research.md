# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/i2c/sil164_drv.c

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/i2c/sil164_drv.c`
- Purpose: Driver for Silicon Image SiI164 external TMDS transmitter, handling detect/save/restore/dpms/mode_set and optional dual-link slave discovery.
- Important symbols/configuration: `struct sil164_priv`, register constants `SIL164_*`, helpers `sil164_init_state()`, `sil164_set_power_state()`, encoder ops `sil164_encoder_*`, slave detection via `sil164_detect_slave()`.
- Dependencies/integration: Exposed to main DFP code through `nouveau_i2c_encoder`; configured by `nv04_tmds_slave_init()` in `dfp.c`; uses DRM debug KMS logging and raw I2C access.
- Risks: Detection is minimal and power/state programming is register-driven with sparse validation; dual-link support depends on successful probe of a secondary I2C address and mode clock threshold logic.
- Study notes: This is a lean transmitter driver: detect device, optionally find second slave, then map DRM mode/DPMS actions to a handful of SiI164 control registers.
