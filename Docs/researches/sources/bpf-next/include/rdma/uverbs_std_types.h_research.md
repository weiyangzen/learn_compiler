# Research: sources/bpf-next/include/rdma/uverbs_std_types.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/rdma/uverbs_std_types.h`
- Purpose: helper layer for common uverbs object operations: lookup, destroy, allocation, finalization, and flow-resource bookkeeping.
- Important symbols: `uobj_get_read/write/destroy`, `uobj_perform_destroy`, `uobj_alloc`, `uobj_put_*`, and `uobj_finalize_uobj_create`; `struct uverbs_api_object` holds resolved object type metadata; `struct ib_uflow_resources` and `struct ib_uflow_object` manage flow-related attached resources.
- Dependencies/integration: uses `uverbs_types.h`, `uverbs_ioctl.h`, `ib_user_ioctl_verbs.h`, and core uobject functions like `rdma_lookup_get_uobject()` and `rdma_alloc_begin_uobject()`.
- Risks: the macros enforce handle type expectations via compile-time checks, but lifetime is still manual; mixing read/write/destroy lookup modes or missing the finalize/abort step will break uobject state transitions.
- Study notes: this is the bridge between parsed ioctl attrs and concrete `ib_uobject` lifecycles. Follow `uobj_alloc()` and `uobj_finalize_uobj_create()` when studying object-creation handlers.
