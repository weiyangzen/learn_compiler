# Research: sources/bpf-next/drivers/media/dvb-frontends/dvb-pll.c

Source group: `group-002116-f424c0d2916d`
Grouped report: `Docs/researches/groups/group-002116-f424c0d2916d_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/dvb-pll.c`
Generic “simple PLL” tuner library for DVB frontends: it models many tuner variants as `struct dvb_pll_desc` tables, then turns `dtv_property_cache` frequency/bandwidth into 4-byte I2C programming sequences via `dvb_pll_configure()`. Key integration points are `dvb_pll_attach()`, the `dvb_tuner_ops` methods (`set_params`, `calc_regs`, `init`, `sleep`), the `pll_list[]` ID map, and per-model hooks like `thomson_dtt759x_bw()` / `opera1_bw()` that patch bandwidth or LPF bits, sometimes with extra I2C writes before the final transfer. Dependencies are the DVB frontend core, I2C, `ida` allocation, and module/i2c-driver plumbing; notable risks are heavy reliance on magic per-tuner tables, `BUG_ON()` on descriptor IDs, multiple helper paths that ignore/partially handle I2C errors, and an asymmetric lifetime split where `ida_free()` happens in `.remove()` but not in `dvb_pll_release()`, which is worth tracing for legacy `dvb_pll_attach()` users.
