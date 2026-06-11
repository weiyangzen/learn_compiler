# Research: sources/bpf-next/drivers/media/dvb-frontends/ascot2e.c

Source group: `group-002106-f2788ee1dbd3`
Grouped report: `Docs/researches/groups/group-002106-f2788ee1dbd3_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/ascot2e.c`
- Purpose: Sony ASCOT2E terrestrial/cable tuner driver implementing `dvb_tuner_ops` for DVB-T/T2/C.
- Important symbols: `struct ascot2e_priv`, `ascot2e_band_sett ascot2e_sett[]`, power-state helpers, `ascot2e_get_tv_system()`, `ascot2e_set_params()`, `ascot2e_attach()`.
- Dependencies: public config from `ascot2e.h`, Linux I2C/DVB APIs, optional frontend `i2c_gate_ctrl`, plus an optional parent callback `set_tuner_callback`.
- Integration role: attaches onto an existing frontend and fills `fe->ops.tuner_ops`; tuning logic chooses register templates from delivery system and bandwidth.
- Risks: many I2C helper calls in init/tune ignore return codes, so failures may silently continue. `xtal_freq_mhz` exists in config but visible code hardcodes 16 MHz startup values instead of using it.
- Study notes: the large `ascot2e_sett[]` table is the core per-standard tuning policy; `set_params()` writes a long register burst derived from it and rounds frequency to 25 kHz.
