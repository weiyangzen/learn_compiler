# Research: sources/bpf-next/drivers/media/dvb-frontends/af9033_priv.h

Source group: `group-002106-f2788ee1dbd3`
Grouped report: `Docs/researches/groups/group-002106-f2788ee1dbd3_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/af9033_priv.h`
- Purpose: private data tables for AF9033/IT9135: clock-to-ADC LUT, bandwidth coefficients, OFSM init sequences, tuner init sequences, and a NorDig power reference table.
- Important symbols: `clock_adc_lut[]`, `coeff_lut[]`, `ofsm_init*[]`, `tuner_init_*[]`, `power_reference[][]`.
- Dependencies: kernel math/log helpers, regmap, public `af9033.h`.
- Integration role: feeds `af9033_init()` and `af9033_set_frontend()` with nearly all hardware programming data and signal-strength normalization.
- Risks: like AF9013, this is register-magic territory; table edits are high-impact. The presence of many IT9135-specific sequences means tuner ID mismatches will misprogram the chip badly.
- Study notes: if studying lock/performance problems, correlate chosen tuner init table plus `clock_adc_lut` entry before touching algorithmic code.
