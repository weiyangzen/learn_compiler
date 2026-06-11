# Research: sources/bpf-next/drivers/media/dvb-frontends/helene.c

Source group: `group-002116-f424c0d2916d`
Grouped report: `Docs/researches/groups/group-002116-f424c0d2916d_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/helene.c`
Large Sony HELENE tuner driver supporting terrestrial/cable and satellite modes, with explicit power-state handling, extensive register programming helpers, a large `terr_params[]` tuning table, and separate tuning flows in `helene_set_params_t()` and `helene_set_params_s()`. Important integration points are `helene_attach()`, `helene_attach_s()`, the I2C-driver `helene_probe()`, `helene_get_tv_system()`’s mapping from DVB properties to internal `enum helene_tv_system_t`, and the `set_tuner_callback` hook that lets a parent device switch RF paths. Major study/risk areas are the dense magic-number register sequences, many helper calls whose return codes are ignored during initialization/power-state changes, dual configuration of terrestrial-only/satellite-only/combined `dvb_tuner_ops`, and redundant config fields (`xtal_freq_mhz` exists in the header but this implementation keys off `xtal`).
