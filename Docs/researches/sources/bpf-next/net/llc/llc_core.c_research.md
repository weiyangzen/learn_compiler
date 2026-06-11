# Research: sources/bpf-next/net/llc/llc_core.c

Source group: `group-004087-125fde6276e0`
Grouped report: `Docs/researches/groups/group-004087-125fde6276e0_research.md`

## `sources/bpf-next/net/llc/llc_core.c`
- Purpose: minimal LLC core/module plumbing for SAP registry and packet handler registration.
- Important symbols: global `llc_sap_list`, `llc_sap_open()`, `llc_sap_close()`, `llc_sap_find()`, and module init/exit registering `llc_packet_type` for `ETH_P_802_2`.
- Dependencies: uses RCU/list/spinlock/refcount primitives and the public SAP structure from `net/llc.h`.
- Integration role: creates the global namespace that `llc_input.c`, `llc_sap.c`, `llc_conn.c`, and `/proc` walkers consume.
- Risks/study notes: SAPs are globally tracked, but sysctl/proc setup elsewhere is mostly `init_net` scoped. `llc_sap_close()` warns if sockets remain, then removes the SAP with RCU freeing.
