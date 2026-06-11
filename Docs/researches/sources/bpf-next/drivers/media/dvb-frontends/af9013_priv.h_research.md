# Research: sources/bpf-next/drivers/media/dvb-frontends/af9013_priv.h

Source group: `group-002106-f2788ee1dbd3`
Grouped report: `Docs/researches/groups/group-002106-f2788ee1dbd3_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/af9013_priv.h`
- Purpose: AF9013 private tables and constants: firmware name, register/mask/value table types, coefficient LUTs, demod init sequence, and tuner-specific init sequences.
- Important symbols: `AF9013_FIRMWARE`, `struct af9013_reg_mask_val`, `struct af9013_coeff`, `coeff_lut[]`, `demod_init_tab[]`, and many `tuner_init_tab_*[]`.
- Dependencies: kernel math/log helpers, regmap, firmware, I2C mux, public `af9013.h`.
- Integration role: data backbone for `af9013_init()` and bandwidth coefficient programming in `af9013_set_frontend()`.
- Risks: these tables are opaque hardware magic; accidental edits are high-risk and difficult to validate without hardware. Some tuner init tables also preload AGC calibration values consumed later by signal-strength estimation.
- Study notes: when tracing tuner behavior, start from `state->tuner` selection in `af9013_init()` and then cross-reference the chosen table here.
