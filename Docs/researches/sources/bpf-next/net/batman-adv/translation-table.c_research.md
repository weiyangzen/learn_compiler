# Research: sources/bpf-next/net/batman-adv/translation-table.c

Source group: `group-004029-9464dcd0383e`
Grouped report: `Docs/researches/groups/group-004029-9464dcd0383e_research.md`

## `sources/bpf-next/net/batman-adv/translation-table.c`
- Purpose: full translation-table subsystem for client-to-originator mapping, including local/global TT storage, CRC-based consistency, diff/full TVLV sync, roaming, AP isolation, temporary entries, request/response handling, purge, and netlink dump.
- Important symbols: hash helpers `batadv_tt_hash_find()` / `batadv_choose_tt()`; local/global mutators `batadv_tt_local_add()`, `batadv_tt_local_remove()`, `batadv_tt_global_add()`, `batadv_tt_global_del()`; lookup path `batadv_transtable_search()`; sync path `batadv_tt_tvlv_container_update()`, `batadv_send_tt_request()`, `batadv_send_tt_response()`, `batadv_handle_tt_response()`, `batadv_tt_update_orig()`; roaming support `batadv_send_roam_adv()` and roam counters; lifecycle `batadv_tt_init()/free()` and slab-cache init/destroy.
- Dependencies/config: depends on mesh VLAN/originator structures, custom hash tables, TVLV transport, BLA filtering, netlink generic-family dumping, delayed work, and several UAPI TT/ROAM packet structs.
- Integration role: authoritative client-location database feeding unicast encapsulation, reroute-on-roam/TTVN logic, AP isolation checks, and user-visible TT inspection.
- Risks/study notes: state machine is subtle across flags like `NEW`, `PENDING`, `ROAM`, `TEMP`, `WIFI`, `ISOLA`; correctness relies on RCU plus per-bucket/per-entry/per-orig locks and krefs; MTU limits can cause new local entries to be ignored or aggressive purging via `batadv_tt_local_resize_to_mtu()`; diff-vs-full sync depends on TTVN, cached last changeset, and CRC checks, so partial desync handling is a key study area.
