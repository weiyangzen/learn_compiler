# Research: sources/bpf-next/drivers/media/usb/dvb-usb-v2/lmedm04.c

Source group: `group-002248-060a57e63bdd`
Grouped report: `Docs/researches/groups/group-002248-060a57e63bdd_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/lmedm04.c`
- Purpose: full DVB-USB-v2 driver for Leaguer LME2510/LME2510C-based DVB-S boxes, including firmware download, USB control transport, custom I2C bridge, PID filtering, signal/stat handling, RC decoding, frontend/tuner autodetect, and device registration.
- Important symbols: `struct lme2510_state` is the central runtime state; `lme2510_usb_talk()` is the raw USB command path; `lme2510_i2c_xfer()` implements the bridge protocol; `lme_firmware_switch()` chooses firmware by USB PID and detected frontend; `dm04_lme2510_frontend_attach()` and `dm04_lme2510_tuner()` probe/attach supported demod+tuner combos.
- Configuration and dependencies: module params `debug`, `firmware`, `pid`; firmware names are hardcoded per hardware family; depends on DVB USB core plus frontend/tuner drivers such as `tda10086`, `stv0288`, `stv0299`, `m88rs2000`, `tda826x`, `ix2505v`, `dvb-pll`, `ts2020`, and RC core.
- Integration role: bridges vendor USB protocol into standard DVB frontend ops, then wraps underlying frontend methods (`read_status`, `read_signal_strength`, `set_voltage`, etc.) so lock and signal data can come from interrupt packets while streaming.
- Risks: function-local `static` transfer buffers in `lme2510_enable_pid()` and `lme2510_i2c_xfer()` are shared across devices, but locking is per-device; frontend detection order changes firmware choice and behavior; many protocol bytes are magic values from reverse-engineered hardware behavior; interrupt URB is always resubmitted, so persistent endpoint issues can churn.
- Study notes: the probe path is “USB bridge first, demod/tuner identity second”; signal strength/CNR are synthesized differently per tuner family; RS2000 is treated specially for voltage forwarding and interrupt timeout lock loss.
