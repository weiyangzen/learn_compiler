# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_fcoe.c

Source group: `group-002616-2da2075070a0`
Grouped report: `Docs/researches/groups/group-002616-2da2075070a0_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_fcoe.c`
- Purpose: FCoE offload implementation for `qed`, covering PF start/stop ramrods, per-connection allocation/offload/destroy, stats retrieval, and export of the FCoE operations table.
- Important symbols/configuration:
  - Connection object: `struct qed_fcoe_conn` stores ICID/FW CID, DMA-backed PBL/page addresses for SQ/xferq/confq, MACs, FC IDs, timers, queue selection, and terminate params.
  - Slowpath commands: `qed_sp_fcoe_func_start()`, `qed_sp_fcoe_func_stop()`, `qed_sp_fcoe_conn_offload()`, `qed_sp_fcoe_conn_destroy()` build SPQ ramrods with protocol-specific context.
  - Memory/connection lifecycle: `qed_fcoe_allocate_connection()`, `qed_fcoe_acquire_connection()`, `qed_fcoe_release_connection()`, free-list in `struct qed_fcoe_info`, hash table wrappers `qed_fcoe_acquire_conn()` / `qed_fcoe_release_conn()`.
  - Stats path: `_qed_fcoe_get_tstats()`, `_qed_fcoe_get_pstats()`, `qed_get_protocol_stats_fcoe()`.
  - Exported ops: `qed_get_fcoe_ops()` returns a `qed_fcoe_ops` table wired to common ops, LL2 ops, start/stop, connection management, and stats.
- Dependencies:
  - Uses `qed_dev_api.h` services for queue indices, PTT, and device info; `qed_cxt_*` for CID/task contexts; `qed_sp_*` for ramrods; MCP func info for WWPN/WWNN; LL2/common ops tables; Linux DMA API and hash/list primitives.
  - Controlled by `CONFIG_QED_FCOE` at the header level, but this implementation assumes the protocol/personality and resources are already provisioned by `qed_dev.c`.
- Integration role:
  - Acts as the storage-protocol module layered on top of common `qed` services. Upper-layer FCoE clients acquire the ops table and interact through opaque handles/doorbells rather than raw hardware resources.
  - Depends on `QED_FLAG_STORAGE_STARTED` and `cdev->connections` ownership to coordinate runtime state with the common device object.
- Risks:
  - Connection handle bookkeeping spans both a hash table on `cdev` and CID ownership in context manager; mismatches leak resources or orphan entries.
  - DMA allocation rollback paths are careful but nontrivial; partial failure in multi-page queue setup is easy to regress.
  - Locking protects free-list/CID operations, but hash-table lifecycle is not globally serialized here; callers must obey start/stop/connection ordering.
  - Function start validates `num_cqs` against feature counts derived earlier; mis-sized resources fail late during protocol bring-up.
- Study notes:
  - Read in sequence: exported ops -> start/stop -> acquire/release/offload/destroy -> SPQ ramrod builders.
  - The connection object mostly mirrors ramrod payload layout; comparing field assignments to the HSI structs clarifies firmware ABI expectations.
