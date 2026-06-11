# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_u32.c

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_u32.c`
- Purpose: offloads classic `tc u32` classifier rules into Chelsio hardware filters, including linked buckets for transport-header jumps.
- Important symbols: `fill_match_fields()` maps `tc_u32_key` offsets to filter fields using descriptor tables from `cxgb4_tc_u32_parse.h`; `fill_action_fields()` only supports one action, either drop or egress redirect to another adapter port; `cxgb4_config_knode()` validates protocol, chooses an FTID, handles root vs linked buckets, records jump metadata, builds `struct ch_filter_specification`, and programs the filter; `cxgb4_delete_knode()` scans filter tables by `tc_cookie`, deletes the target filter, and recursively removes filters associated with a deleted link handle.
- Dependencies: tc u32 kernel API/macros (`TC_U32_USERHTID`, `TC_U32_NODE`), filter programming API, bitmap helpers, parse tables in `cxgb4_tc_u32_parse.h`.
- Integration role: older tc offload path alongside flower/matchall; maintains its own jump table `adapter->tc_u32` to emulate u32 linked-bucket parsing in hardware.
- Risks: delete path linearly scans both high-priority and normal filter tables and depends on `fs.tc_cookie` uniqueness; only a narrow subset of matches/actions is supported; linked-bucket state is partially separate from hardware state, so software/hardware divergence would be painful.
- Study notes: the central idea is “compile u32 parsing structure into a one-shot hardware filter spec,” with limited support for jumps to TCP/UDP headers.
