# Research: sources/bpf-next/net/tipc/monitor.h

Source group: `group-004149-c024881aa93f`
Grouped report: `Docs/researches/groups/group-004149-c024881aa93f_research.md`

## `sources/bpf-next/net/tipc/monitor.h`
- Purpose: public monitor API and cached per-link monitor state definition.
- Important symbols/config: `struct tipc_mon_state` with `list_gen`, `peer_gen`, `acked_gen`, and bitfields `monitoring/probing/reset/synched`; APIs for create/delete, peer up/down, prep/receive, threshold get/set, and netlink export.
- Dependencies/integration: link code caches this state per peer/link and uses it to decide whether to probe, include monitor payloads, or force resets.
- Risks: bitfield state is compact but easy to misread; callers must keep state synchronized across link resets and bearer changes.
- Study notes: `tipc_max_domain_size` is exported so link protocol code can size protocol-message payload buffers conservatively.
