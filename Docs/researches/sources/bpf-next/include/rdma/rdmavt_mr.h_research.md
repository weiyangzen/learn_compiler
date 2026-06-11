# Research: sources/bpf-next/include/rdma/rdmavt_mr.h

Source group: `group-003843-6f20bc42aec9`
Grouped report: `Docs/researches/groups/group-003843-6f20bc42aec9_research.md`

## `sources/bpf-next/include/rdma/rdmavt_mr.h`
- Purpose: rdmavt memory-region and scatter/gather traversal definitions.
- Important symbols: `struct rvt_seg`, `rvt_segarray`, `rvt_mregion`, `rvt_lkey_table`, `rvt_sge`, `rvt_sge_state`, and helpers like `rvt_put_mr`, `rvt_get_mr`, `rvt_put_ss`, `rvt_get_sge_length`, `rvt_update_sge`, `rvt_skip_sge`.
- Dependencies: `linux/percpu-refcount.h`.
- Integration role: defines the in-memory mapping model behind rdmavt MRs, including segmented backing storage, lkey publication, and per-transfer SGE walking. It is the private MR engine behind rdmavt data movement.
- Risks: refcounting and SGE state progression are hot-path and easy to get wrong. `rvt_update_sge` mixes MR lifetime, segment rollover, and state mutation; invalid `lkey` or map bounds would be serious data-path bugs.
- Study notes: `rvt_sge_state` is the operational state machine; `rvt_mregion` is the backing metadata. Read those together to understand how RDMA reads/writes advance through registered memory.
