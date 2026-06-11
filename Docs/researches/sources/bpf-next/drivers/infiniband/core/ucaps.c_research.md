# Research: sources/bpf-next/drivers/infiniband/core/ucaps.c

Source group: `group-001968-79ad5ce4f072`
Grouped report: `Docs/researches/groups/group-001968-79ad5ce4f072_research.md`

## `sources/bpf-next/drivers/infiniband/core/ucaps.c`
Purpose: manages per-capability `/dev/infiniband/*` character devices representing user capability tokens and resolves them back into a bitmask from supplied FDs.

- Important symbols: `ib_create_ucap()`, `ib_remove_ucap()`, `ib_get_ucaps()`, `ib_cleanup_ucaps()`, internal `ib_ucaps_init()`, `get_devt_from_fd()`, `get_ucap_from_devt()`.
- Data model: global `ucaps_list[RDMA_UCAP_MAX]`, one `ib_ucap` per type with `cdev`, `device`, and `kref`. Types start at `RDMA_UCAP_MLX5_CTRL_LOCAL`; names are hardcoded in `ucap_names`.
- Dependencies: `rdma/ib_ucaps.h`, char-device/class APIs, fd lookup via `fget`, and a global mutex for serialization.
- Integration role: lets drivers publish capability-bearing device nodes and later validate user-supplied FDs into a capability bitmask.
- Risks: `ib_get_ucaps()` treats any unknown fd/device as fatal; type-to-device matching is linear over the array; lifetime relies on all callers balancing `ib_create_ucap()`/`ib_remove_ucap()`.
- Study notes: this is a narrow infrastructure file with ABI implications through device-node naming and permissions (`0600` under `/dev/infiniband/`).
