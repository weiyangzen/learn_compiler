# Research: sources/bpf-next/net/x25/x25_link.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/x25/x25_link.c`
- Purpose: X.25 link-neighbor management and restart/clear control-frame handling.
- Important symbols/config: global `x25_neigh_list`; T20 timer machinery; `x25_link_control()` processes restart/diagnostic frames; `x25_transmit_link()` queues or sends based on link state; `x25_link_device_up()/down()` create and remove neighbors; `x25_subscr_ioctl()` exposes per-device subscription settings.
- Dependencies/integration: driven by netdevice notifier events from `af_x25.c` and by device send/receive helpers in `x25_dev.c`.
- Risks/study notes: neighbor lifetime spans device refs, refcounts, and list membership; link restart handling can forcibly kill all virtual calls on a neighbor.
