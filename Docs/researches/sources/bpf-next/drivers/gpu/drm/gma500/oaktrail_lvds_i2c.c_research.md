# Research: sources/bpf-next/drivers/gpu/drm/gma500/oaktrail_lvds_i2c.c

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/oaktrail_lvds_i2c.c`
- Purpose: bit-banged LVDS DDC bus over LPC GPIO on Atom E6xx/Oaktrail, used when standard DDC access is unavailable.
- Key symbols/config: hardcoded LPC GPIO register block offsets (`RGIO`, `RGLVL`, etc.), clock/data lines on `GPIOSUS[3]/[4]`, and per-line helpers `get_*`/`set_*`; `oaktrail_lvds_i2c_init()` returns a `gma_i2c_chan` with `udelay = 100`.
- Dependencies/integration/risks: depends on `dev_priv->lpc_gpio_base` discovered in `psb_drv.c`; used as fallback in `oaktrail_lvds_init()`. Risk: direct I/O port programming is very platform-specific and there is no explicit destroy helper in this file; callers must route cleanup through `gma_i2c_destroy()`.
