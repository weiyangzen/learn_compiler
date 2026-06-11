# Research: sources/bpf-next/drivers/media/dvb-frontends/gp8psk-fe.c

Source group: `group-002116-f424c0d2916d`
Grouped report: `Docs/researches/groups/group-002116-f424c0d2916d_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/gp8psk-fe.c`
Frontend wrapper for Genpix USB DVB-S/Turbo-FEC hardware, delegating actual transport to a device-specific callback table `struct gp8psk_fe_ops` (`in`, `out`, `reload`). Core logic is in `gp8psk_fe_set_frontend()`, which maps DVB delivery-system/modulation/FEC choices into a 10-byte firmware command, plus status polling via `GET_SIGNAL_LOCK`/`GET_SIGNAL_STRENGTH` and DiSEqC/LNB-control passthrough methods. Dependencies are entirely on the callback ABI and DVB core; risks include unchecked callback return values in some paths, in-place rewriting of `dtv_property_cache.delivery_system` for Turbo-FEC compatibility, and a code comment already flagging the DiSEqC burst encoding as probably wrong.
