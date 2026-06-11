# Research: sources/bpf-next/drivers/media/firewire/firedtv-fe.c

Source group: `group-002128-f13df4ed3661`
Grouped report: `Docs/researches/groups/group-002128-f13df4ed3661_research.md`

## `sources/bpf-next/drivers/media/firewire/firedtv-fe.c`
- Purpose: frontend-facing DVB operations for FireDTV devices.
- Important symbols: `fdtv_dvb_init()` establishes FireWire CMP connection and starts ISO reception; `fdtv_sleep()` tears it down; `fdtv_set_frontend()` calls `avc_tuner_dsd`; `fdtv_frontend_init()` populates `dvb_frontend_ops/info` based on `fdtv->type`.
- Dependencies: AV/C/CMP helpers, ISO transport helpers, DVB frontend core.
- Integration role: presents a normal `dvb_frontend` to DVB core while internally speaking AV/C.
- Risks: `diseqc_send_burst()` is stubbed to always succeed without sending anything; read-status returns full lock whenever `no_rf` is clear, so status granularity is limited; frontend caps are hand-declared per model.
- Study notes: all real tuning/config work happens in `firedtv-avc.c`; this file is mostly API adaptation.
