# Research: sources/bpf-next/drivers/media/dvb-frontends/lgdt3306a.c

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lgdt3306a.c`
LGDT3306A ATSC/QAM-B demodulator driver implementing full `dvb_frontend_ops`, low-level 16-bit register I2C access, transport-stream bus control, tuning, lock polling, SNR/BER/ucblock reporting, and optional tuner I2C mux exposure. Key state is `struct lgdt3306a_state`; important runtime knobs are module params `debug` and `forced_manual`, plus config-driven IF frequencies, MPEG mode/polarity, crystal MHz, and repeater policy.

It depends on DVB core, I2C, and `i2c-mux`; integration is via legacy `lgdt3306a_attach()` and also as an `i2c_driver` that allocates a muxed tuner adapter and returns `fe`/`i2c_adapter` through platform data. Risks/study notes: heavy use of magic register sequences, heuristic chip detection in `attach()`, `sleep()` drops errors and always returns 0, many signal metrics are empirically derived, and lock acquisition behavior differs for VSB vs QAM with repeated timed polls.
