# Research: sources/bpf-next/net/batman-adv/main.c

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/main.c`
- Purpose: module entry/exit, mesh-interface init/free orchestration, packet receive dispatch registration, common helpers, and user-event emission.
- Important symbols/config: globals `batadv_hardif_list`, `batadv_hardif_generation`, `batadv_event_workqueue`, dispatch table `batadv_rx_handler[]`, `batadv_init/exit`, `batadv_mesh_init/free`, `batadv_batman_skb_recv`, `batadv_recv_handler_register/unregister`, `batadv_get_vid`, `batadv_skb_set_priority`, and `batadv_throw_uevent`.
- Dependencies/integration: wires together TT, originator, BATMAN_V, BLA, DAT, multicast, GW, hard-interface notifier, rtnl link ops, and generic netlink; `batadv_recv_handler_init()` also contains `BUILD_BUG_ON()` protocol-size checks that act as ABI guards against packet-struct drift.
- Risks: init/unwind order matters because many subsystems depend on TT/originator state; receive dispatch trusts `packet_type` indexing after only a short header/version check; mesh-free ordering intentionally avoids late RCU callbacks touching freed TT data.
- Study notes: this is the best entrypoint for the subset: follow module init, then mesh init order, then receive handler installation to understand how the rest of the files plug together.
