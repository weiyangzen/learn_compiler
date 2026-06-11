# Research: sources/bpf-next/drivers/gpu/drm/gma500/intel_i2c.c

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/intel_i2c.c`
- Purpose: generic GPIO-backed I2C adapter for the driver, used for DDC/control paths outside GMBUS; `gma_i2c_create()` registers a bit-banged bus and `gma_i2c_destroy()` tears it down.
- Key symbols/config: `struct gma_i2c_chan` carries `drm_dev`, GPIO register, and `i2c_algo_bit_data`; line control uses `set_clock/set_data/get_clock/get_data`; timing is `I2C_RISEFALL_TIME`/`algo.udelay = 20`, timeout `usecs_to_jiffies(2200)`.
- Dependencies/integration/risks: depends on MMIO `REG_READ/WRITE` from `psb_drv.h` and Linux I2C bit-algo; used by LVDS/DDC code. Study note: this preserves GPIO pull-up-disable bits in software on each write, which is a common hardware quirk pattern repeated elsewhere.
