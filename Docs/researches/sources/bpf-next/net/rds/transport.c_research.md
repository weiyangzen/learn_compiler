# Research: sources/bpf-next/net/rds/transport.c

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rds/transport.c`
- Purpose: transport registry and selection layer for RDS.
- Important symbols/configuration: `rds_trans_modules[]` maps transport type to autoloadable module name; `transports[]` plus `rds_trans_sem` hold registered transports; `rds_trans_get_preferred()` selects the first transport whose `laddr_check()` succeeds, with loopback fast-path to `rds_loop_transport`; `rds_trans_stats_info_copy()` fans out stats collection.
- Dependencies: module loader, transport descriptors from individual modules, loopback transport.
- Integration role: central plug-in point allowing generic RDS code to locate and reference a transport implementation by type or by destination/local-address suitability.
- Risks: preferred transport choice is first-match in registration order; unloading correctness depends on module refcounting via `try_module_get/module_put`.
- Study notes: TCP is module name `rds_tcp`; IB is `rds_rdma`; stats iteration unmaps the iterator first via `rds_info_iter_unmap()`.
