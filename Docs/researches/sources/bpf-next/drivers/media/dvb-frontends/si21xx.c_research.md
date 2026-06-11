# Research: sources/bpf-next/drivers/media/dvb-frontends/si21xx.c

Source group: `group-002121-a9baa59500c2`
Grouped report: `Docs/researches/groups/group-002121-a9baa59500c2_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/si21xx.c`
- Purpose: DVB-S demodulator driver for Silicon Labs SI2109/SI2110, exposing a `dvb_frontend` with init, tune, status, DiSEqC, LNB voltage/tone, and sleep operations.
- Important symbols/config: large register map macros; `struct si21xx_state` caches `i2c`, config, frontend, `errmode`, and ADC sample rate `fs`; `serit_sp1511lhb_inittab[]` is the hard-coded bring-up script; `si21xx_ops` binds Linux DVB callbacks.
- Dependencies/integration: talks over raw I2C via `i2c_transfer`; consumes `struct si21xx_config` from `si21xx.h`; integrates with DVB core through `dvb_frontend_ops`, tuner properties in `dtv_property_cache`, and SEC/DiSEqC APIs.
- Risks: many write/read call sites ignore return values (`si21xx_init`, `si21xx_set_symbolrate`, status readers); `si21_readreg()` returns data even on transfer failure, so callers cannot distinguish stale/invalid reads; tuning math is heavily magic-number based and unit conversions are non-obvious (`frequency` scaled by 10, `symbol_rate / 100`), making regression risk high.
- Study notes: tuning flow is `set_frontend` -> sample-rate/interference heuristic -> PLL/coarse/fine tune registers -> `si21xx_setacquire`; lock decoding in `si21_read_status()` bit-reorders `LOCK_STATUS_REG_1`; attach accepts only chip IDs `0x04` and `0x14`.
