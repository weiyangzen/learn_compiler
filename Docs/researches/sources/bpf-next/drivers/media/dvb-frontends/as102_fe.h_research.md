# Research: sources/bpf-next/drivers/media/dvb-frontends/as102_fe.h

Source group: `group-002106-f2788ee1dbd3`
Grouped report: `Docs/researches/groups/group-002106-f2788ee1dbd3_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/as102_fe.h`
- Purpose: backend interface header for the AS102 frontend wrapper.
- Important symbols: `struct as102_fe_ops` and `as102_attach()`.
- Dependencies: includes `as102_fe_types.h`.
- Integration role: parent transport/device drivers implement these callbacks so `as102_fe.c` can present a DVB frontend without knowing command transport details.
- Risks: no attach-time capability negotiation; missing callbacks would fail later at runtime.
- Study notes: this is intentionally minimal and separates protocol transport from DVB frontend glue.
