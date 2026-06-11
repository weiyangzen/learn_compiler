# Research: sources/bpf-next/drivers/media/dvb-frontends/as102_fe.c

Source group: `group-002106-f2788ee1dbd3`
Grouped report: `Docs/researches/groups/group-002106-f2788ee1dbd3_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/as102_fe.c`
- Purpose: thin DVB-T frontend adapter for Abilis AS102 hardware, delegating almost all device actions to an injected `as102_fe_ops` backend.
- Important symbols: `struct as102_state`, `as102_fe_set_frontend/get_frontend/read_status`, `as102_attach()`, `as102_fe_get_code_rate()`.
- Dependencies: public ABI/types from `as102_fe.h` and `as102_fe_types.h`, DVB frontend core. No direct I2C/register access is implemented here.
- Integration role: wraps backend command hooks into standard `dvb_frontend_ops`, caches basic signal/BER/stat info, and exports `as102_attach()` for parent drivers.
- Risks: `read_signal_strength()` formula looks suspiciously oversized and lacks obvious normalization/clamping; status mapping sets `*status = TUNE_STATUS_NOT_TUNED` in the default branch even though that is not an `fe_status` bitmask. Those are worth verifying.
- Study notes: hierarchy handling in `set_frontend()` explicitly special-cases HP/LP selection when one code rate is `FEC_NONE`.
