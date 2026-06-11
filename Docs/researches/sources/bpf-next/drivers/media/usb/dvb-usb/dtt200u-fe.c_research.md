# Research: sources/bpf-next/drivers/media/usb/dvb-usb/dtt200u-fe.c

Source group: `group-002251-254c38939361`
Grouped report: `Docs/researches/groups/group-002251-254c38939361_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/dtt200u-fe.c`
- Purpose: software frontend implementation for DTT200U-class receivers where tuning/status is done through device-specific USB commands rather than a separate demod driver.
- Important symbols: `struct dtt200u_fe_state`; frontend ops handlers `dtt200u_fe_read_status`, `read_ber`, `read_unc_blocks`, `read_signal_strength`, `read_snr`, `fe_init`, `fe_sleep`, `set_frontend`, `get_frontend`, `get_tune_settings`, `release`; exported attach `dtt200u_fe_attach`; `dtt200u_fe_ops`.
- Dependencies: command constants from `dtt200u.h`, generic USB bulk helper `dvb_usb_generic_rw/write`, mutexes, DVB frontend core.
- Integration role: provides a fake demod/frontend object attached by `dtt200u.c`. It translates frontend API calls directly into proprietary USB commands.
- Risks: `get_frontend` returns cached `state->fep`, but `set_frontend` never updates that cache in the visible code; tune status uses simple magic status bytes; frequency conversion truncates to units of 250 kHz.
- Study notes: this is a good example of a “USB-native frontend” with no separate I2C demod/tuner layers.
