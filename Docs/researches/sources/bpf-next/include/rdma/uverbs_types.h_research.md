# Research: sources/bpf-next/include/rdma/uverbs_types.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/rdma/uverbs_types.h`
- Purpose: defines the low-level object model behind uverbs: type classes, lookup modes, ufile state, and generic allocation/destruction operations.
- Important symbols: `enum rdma_lookup_mode`; `struct uverbs_obj_type_class` virtualizes alloc/lookup/destroy/remove/swap flows; `struct uverbs_obj_type`, `uverbs_obj_idr_type`, and `uverbs_obj_fd_type` specialize IDR- and FD-backed objects; `struct ib_uverbs_file` stores per-open-file context and uobject registries.
- Dependencies/integration: tied closely to `ib_uobject`, `ib_uverbs_file`, file operations, krefs, xarray/IDR-like storage, and remove reasons from the RDMA core.
- Risks: the documented valid call sequences matter; destroy mode is intentionally different from write mode, and misordering `alloc_begin/commit/abort` or `lookup_get/put` can leak handles or leave half-detached hardware objects.
- Study notes: this header explains the object-lifetime contract more than the implementation. Read its sequence comments carefully before looking at uverbs object handlers.
