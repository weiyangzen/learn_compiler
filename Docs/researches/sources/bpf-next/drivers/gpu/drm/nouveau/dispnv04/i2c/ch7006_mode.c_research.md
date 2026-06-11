# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/i2c/ch7006_mode.c

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/i2c/ch7006_mode.c`
- Purpose: CH7006 timing tables, norm tables, fixed-point signal calculations, and register-state serialization helpers.
- Important symbols/configuration: `ch7006_tv_norm_names`, `ch7006_tv_norms`, `ch7006_modes`, `ch7006_lookup_mode()`, setup helpers `ch7006_setup_levels/subcarrier/pll/power_state/properties`, raw I2C access/state load-save helpers.
- Dependencies/integration: Consumed by `ch7006_drv.c`; uses `fixed` arithmetic and register-field macros from `ch7006_priv.h`; table contents encode valid modes per TV norm and scale option.
- Risks: Large table-driven hardware programming with undocumented or inferred values; PLL search is brute-force and assumes static chip limits; fixed-point math and property interpolation can be fragile if extended.
- Study notes: The most important idea is that CH7006 mode support is not generic DRM timing programming; it is a lookup-and-specialize model over carefully curated timing tables.
