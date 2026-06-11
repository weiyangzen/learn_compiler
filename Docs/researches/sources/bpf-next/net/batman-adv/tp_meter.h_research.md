# Research: sources/bpf-next/net/batman-adv/tp_meter.h

Source group: `group-004029-9464dcd0383e`
Grouped report: `Docs/researches/groups/group-004029-9464dcd0383e_research.md`

## `sources/bpf-next/net/batman-adv/tp_meter.h`
- Purpose: exported TP meter lifecycle and receive API.
- Important symbols: `batadv_tp_meter_init()`, `batadv_tp_start()`, `batadv_tp_stop()`, `batadv_tp_meter_recv()`.
- Dependencies/config: minimal public surface over the larger implementation in `tp_meter.c`.
- Integration role: used by ICMP handling and module init/control paths.
- Risks/study notes: API is intentionally narrow; all protocol details stay private to the `.c` file.
