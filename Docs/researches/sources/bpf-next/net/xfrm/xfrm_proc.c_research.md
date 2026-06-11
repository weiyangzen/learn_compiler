# Research: sources/bpf-next/net/xfrm/xfrm_proc.c

Source group: `group-004160-bfe880b87d41`
Grouped report: `Docs/researches/groups/group-004160-bfe880b87d41_research.md`

## `sources/bpf-next/net/xfrm/xfrm_proc.c`
- Purpose: exports per-net XFRM statistics to `/proc/net/xfrm_stat`.
- Important symbols: `xfrm_mib_list` defines the exported counter names/order; `xfrm_statistics_seq_show()` snapshots counters; `xfrm_proc_init()/xfrm_proc_fini()` create/remove the proc entry.
- Dependencies/configuration: depends on `net->mib.xfrm_statistics`, `snmp_get_cpu_field_batch_cnt()`, and `xfrm_state_update_stats(net)` to fold in device/offload-maintained state before printing.
- Integration role: read-only observability surface for many `XFRM_INC_STATS()` sites spread across policy, state, input, output, and replay code.
- Risks: output is best-effort, not a globally atomic snapshot; values can change while iterating, which is normal for proc stats. If callers forget to update device stats before reads, offload counters would drift, hence the explicit `xfrm_state_update_stats()`.
- Study notes: use this file as the name map for runtime counters when reading the larger XFRM codepaths.
