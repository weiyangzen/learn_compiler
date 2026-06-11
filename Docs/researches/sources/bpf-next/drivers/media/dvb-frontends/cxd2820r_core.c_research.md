# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2820r_core.c

Source group: `group-002108-c9e582544a63`
Grouped report: `Docs/researches/groups/group-002108-c9e582544a63_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2820r_core.c`
- Purpose: common CXD2820R core implementing probing, frontend op dispatch, GPIO handling, I2C gate control, and the legacy attach wrapper.
- Important symbols: `cxd2820r_wr_reg_val_mask_tab()` is the central register-table writer; `cxd2820r_search()` implements custom lock search and DVB-T/T2 fallback; `cxd2820r_probe()` sets up two regmaps via two I2C addresses/banks.
- Configuration/deps: depends on regmap ranged windows, optional GPIOLIB, and `cxd2820r_priv` helpers from T/T2/C modules.
- Integration role: exposes a single `dvb_frontend_ops` that dispatches to `*_t`, `*_t2`, or `*_c` implementations based on `dtv_property_cache.delivery_system`.
- Risks: `get_frontend()` dispatches on the cache’s `delivery_system`, not solely on `priv->delivery_system`; the search path mutates `c->delivery_system` when retrying DVB-T vs DVB-T2; GPIO setup has a split path depending on `CONFIG_GPIOLIB`.
- Study notes: this file is the architectural center. The legacy `cxd2820r_attach()` is just a wrapper that instantiates an I2C client and retrieves the frontend through probe-populated platform data.
