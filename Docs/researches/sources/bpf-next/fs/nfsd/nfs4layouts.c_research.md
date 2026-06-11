# Research: sources/bpf-next/fs/nfsd/nfs4layouts.c

Source group: `group-003618-a80d5826ddd2`
Grouped report: `Docs/researches/groups/group-003618-a80d5826ddd2_research.md`

## `sources/bpf-next/fs/nfsd/nfs4layouts.c`
- **Purpose:** Implements pNFS layout state management: layout stateids, layout segment tracking/merge/return, deviceid mapping, layout recall callbacks, and fencing after failed recalls.
- **Important symbols/configuration:** `nfsd4_layout_ops[LAYOUT_TYPE_MAX]` dispatches to layout-type-specific backends (`flexfiles`, `block`, `scsi`) when configured; `struct nfs4_layout` stores one granted segment; `nfs4_layout_cache` and `nfs4_layout_stateid_cache` back allocations; `DEVID_HASH_*` manages export fsid→deviceid mapping.
- **Dependencies:** Ties into NFSD state/file/client structures, kernel leases (`lease_manager_operations`), delayed work, block-device interfaces, and callback support via `nfsd4_init_cb(..., NFSPROC4_CLNT_CB_LAYOUT)`.
- **Integration role:** This is the backend for pNFS ops exposed in `nfs4proc.c` (`LAYOUTGET`, `LAYOUTCOMMIT`, `LAYOUTRETURN`, `GETDEVICEINFO`). Backend-specific layout drivers provide `proc_layoutget`, `proc_layoutcommit`, `proc_getdeviceinfo`, `fence_client`, and capability bits.
- **State/lifecycle:** `nfsd4_alloc_layout_stateid()` creates a layout stateid, attaches it to client and file lists, grabs/derives an `nfsd_file`, and installs a lease for recall conflict handling. `nfsd4_free_layout_stateid()` tears down callback/fence work, list membership, lease state, and recall accounting.
- **Layout tracking:** `nfsd4_insert_layout()` merges overlapping compatible segments when possible; `nfsd4_return_file_layout()` trims or removes returned segments; `nfsd4_recall_conflict()` recalls other clients’ layouts on the same file before granting a new one.
- **Recall/fencing path:** `nfsd4_cb_layout_*` drives `CB_LAYOUTRECALL`. If recall does not complete in time, lease timeout invokes `nfsd4_layout_lm_breaker_timedout()`, which may schedule `nfsd4_layout_fence_worker()` to repeatedly fence the client until success or layout disappearance.
- **Risks:** Lock ordering is delicate (`fi_lock`, `ls_lock`, `ls_mutex`, client lock); split returns are explicitly unsupported and only partially handled; fence retries are intentionally indefinite; layout recall completion and delayed work re-arming rely on careful reference counting and pending-work checks.
- **Study notes:** Follow `nfsd4_preprocess_layout_stateid() -> nfsd4_insert_layout() -> nfsd4_cb_layout_done()` to see the full grant/recall/fence lifecycle.
