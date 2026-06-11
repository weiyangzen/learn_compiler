# Research: sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_prueth_switch.c

Source group: `group-002669-a38e9c1c2673`
Grouped report: `Docs/researches/groups/group-002669-a38e9c1c2673_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_prueth_switch.c`
- Switch-mode support layer. It defines switch-specific queue layouts, shared-RAM FDB management, asynchronous learning/purge work, switch-mode host/port queue configuration, and dual-PRU boot/shutdown helpers.
- Important symbols: `sw_queue_infos` and `rx_queue_infos` are the switch-mode queue maps; `icssm_prueth_sw_fdb_*` functions implement search/insert/delete/move/update in the shared-memory FDB; `icssm_prueth_sw_hostconfig()` and `icssm_prueth_sw_port_config()` program firmware tables.
- Dependencies: depends on `icssm_prueth.h`, `icssm_prueth_fdb_tbl.h`, shared-memory constants from `icssm_switch.h`, and remoteproc APIs for booting both PRUs.
- Integration role: called from `icssm_prueth.c` when the device is in switch mode, and from `icssm_switchdev.c` for bridge/FDB/STP-triggered control-plane updates.
- Risks/study notes: the FDB algorithms are array-compaction logic over MMIO-backed storage, so ordering/index consistency is easy to break; `icssm_prueth_sw_do_purge_fdb()` clears dynamic entries in place without compacting the table or updating bucket indices, which looks fragile; `is_static` is accepted by delete helpers but not used in visible code.
