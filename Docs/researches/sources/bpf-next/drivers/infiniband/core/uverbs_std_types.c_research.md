# Research: sources/bpf-next/drivers/infiniband/core/uverbs_std_types.c

Source group: `group-001970-fafb697e9dbe`
Grouped report: `Docs/researches/groups/group-001970-fafb697e9dbe_research.md`

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types.c`
- Purpose: declares several core standard uverbs objects and their destroy methods, plus shared free/destroy helpers for common object types.
- Important symbols: `uverbs_free_ah/flow/mw/rwq_ind_tbl/xrcd/pd()` implement object-specific destruction and reference/usecount checks; `ib_uverbs_free_event_queue()` closes and drains event queues; `DECLARE_UVERBS_NAMED_OBJECT/METHOD_*` macros define object trees; `uverbs_def_obj_intf[]` exports them into the global UAPI definition chain.
- Dependencies/config: depends on driver ops like `destroy_flow`, `destroy_rwq_ind_table`, `dealloc_xrcd`, `dealloc_pd`, plus type/class allocation macros from `rdma/uverbs_std_types.h`.
- Integration role: supplies reusable “standard object” definitions consumed by `uverbs_uapi.c` when building the per-device parse tree.
- Risks: many frees rely on external refcounts (`usecnt`, `refcnt`) and return `-EBUSY`; event queue teardown assumes producers stop once `is_closed` is set.
- Study notes: the macro declarations are the key artifact here; the helpers mostly exist to bind generic UAPI object declarations to concrete destroy semantics.
