# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_iscsi.c

Source group: `group-002617-572ffa775b39`
Grouped report: `Docs/researches/groups/group-002617-572ffa775b39_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_iscsi.c`
- Purpose: iSCSI offload implementation, covering function start/stop ramrods, connection acquire/offload/update/terminate flows, connection object caching, stats retrieval, and export of the public `qed_iscsi_ops`.
- Important symbols: `struct qed_iscsi_conn`, async callback `qed_iscsi_async_event`, ramrod builders (`qed_sp_iscsi_func_start`, `qed_sp_iscsi_conn_offload`, `qed_sp_iscsi_conn_update`, `qed_sp_iscsi_conn_terminate`, `qed_sp_iscsi_mac_update`, `qed_sp_iscsi_func_stop`), connection lifecycle (`qed_iscsi_allocate_connection`, `qed_iscsi_acquire_connection`, `qed_iscsi_release_connection`, `qed_iscsi_free_connection`), stats helpers reading storm RAM via IRO offsets, exported ops table `qed_iscsi_ops_pass`.
- Configuration/constants: queue sizing comes from `pf_params.iscsi_pf_params`; the code assumes offload flags like `offl_flags = 0x1` during `qed_iscsi_offload_conn`; DBQ/BDQ addresses are derived from hardware resource starts.
- Dependencies: SPQ/ramrod infrastructure, context/CID allocation, chain allocator, LL2 ops, iSCSI HSI structs, IRO offset macros, interrupt SB numbering (`qed_get_igu_sb_id`), and hardware stats reads via `qed_memcpy_from`.
- Integration role: protocol glue between the generic QED core and consumers of `linux/qed/qed_iscsi_if.h`. It owns software connection objects and converts user-facing offload/update requests into firmware ramrods.
- Risks: connection lookup uses a hash keyed by `icid`; lifecycle correctness depends on callers releasing all connections before `stop`; `qed_iscsi_change_mac()` ignores its `mac` argument and posts a MAC update using the existing stored connection state, which looks suspicious; many fields are copied directly from caller-provided params with minimal validation.
- Study notes: follow the public ops table bottom-up. The main execution path is `start -> acquire_conn -> offload_conn/update/destroy -> release_conn -> stop`. Stats collection is separate and reads per-storm counters directly from BAR0 RAM.
