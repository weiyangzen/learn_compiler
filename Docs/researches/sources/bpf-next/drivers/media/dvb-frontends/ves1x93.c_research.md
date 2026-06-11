# Research: sources/bpf-next/drivers/media/dvb-frontends/ves1x93.c

Source group: `group-002128-f13df4ed3661`
Grouped report: `Docs/researches/groups/group-002128-f13df4ed3661_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/ves1x93.c`
- Purpose: DVB-S demodulator driver for `VES1893` and `VES1993`.
- Important symbols: `struct ves1x93_state`; per-chip init tables `init_1893_tab/init_1993_tab` and write masks `*_wtab`; `ves1x93_attach()` identifies the chip via register `0x1e`; `ves1x93_ops` exposes DVB-S callbacks.
- Core logic: `ves1x93_set_symbolrate()` derives `BDR`, `BDRI`, filter ratio `FNR`, AGC config, and writes demod timing registers; `ves1x93_set_inversion()` intentionally swaps ON/OFF semantics due to hardware I/Q wiring; `ves1x93_set_frontend()` sequences tuner, inversion, FEC, and symbol rate.
- Status/metrics: `ves1x93_read_status()` retries inconsistent sync states up to 10 times; BER/SNR/signal/UC block functions read hardware counters and sometimes reset them.
- Dependencies: I2C transfer API, DVB frontend core, tuner callbacks, SEC voltage handling, and `ves1x93_config`.
- Integration role: sits between DVB core and an RF tuner; also provides `i2c_gate_ctrl` and LNB voltage control through demod registers.
- Risks: extensive magic register values; `ves1x93_readreg()` returns a negative transfer result truncated into `u8` on error; symbol-rate math is hardware-derived and branchy; `ves1993` requires a special-case avoidance of `ves1x93_clr_bit()` to prevent lock loss.
- Study notes: chip-detection side effects choose both init values and writable register masks, so behavior diverges materially between 1893 and 1993.
