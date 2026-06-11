# Research: sources/bpf-next/drivers/media/usb/dvb-usb/digitv.c

Source group: `group-002251-254c38939361`
Grouped report: `Docs/researches/groups/group-002251-254c38939361_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/digitv.c`
- Purpose: complete DVB-USB driver for Nebula `uDigiTV`, with device-specific USB control messaging, custom I2C bridge, dual-demod attach logic, tuner handling, and legacy RC polling.
- Important symbols: `digitv_ctrl_msg`; `digitv_i2c_xfer`/`digitv_i2c_algo`; `digitv_identify_state`; `digitv_mt352_demod_init` and `digitv_mt352_config`; `digitv_nxt6000_tuner_set_params`; `digitv_frontend_attach`, `digitv_tuner_attach`; `rc_map_digitv_table`; `digitv_rc_query`; `digitv_probe`; `digitv_properties`.
- Dependencies: `digitv.h` protocol constants, DVB USB generic bulk helpers, demods `mt352` and `nxt6000`, tuner PLL attach, Linux I2C and input/RC plumbing.
- Integration role: unlike the `dibusb` family, this file contains almost all board logic locally. It registers a single DVB-USB device definition with firmware loading, frontend selection fallback, and RC initialization in `probe`.
- Risks: USB control protocol only supports up to 4-byte read/write payloads; I2C xfer warns but does not fully support `num > 2`; tuner setup overrides demod/tuner interaction for NXT6000 only; remote matching is manual and drops unknown keys silently aside from debug.
- Study notes: follow `digitv_ctrl_msg` first, then I2C, then the frontend attach fallback. That shows how the driver hides a nonstandard control transport behind the generic DVB-USB model.
