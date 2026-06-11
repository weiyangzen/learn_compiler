# Research: sources/bpf-next/drivers/infiniband/core/uverbs_std_types_flow_action.c

Source group: `group-001970-fafb697e9dbe`
Grouped report: `Docs/researches/groups/group-001970-fafb697e9dbe_research.md`

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_flow_action.c`
- Purpose: minimal standard object definition for flow-action destroy.
- Important symbols: `uverbs_free_flow_action()` rejects destruction if `usecnt` is nonzero, then calls `ops.destroy_flow_action`; the file declares only `UVERBS_METHOD_FLOW_ACTION_DESTROY` and `UVERBS_OBJECT_FLOW_ACTION`.
- Dependencies/config: requires `destroy_flow_action` support.
- Integration role: lets drivers expose flow-action handles while reusing common destroy semantics.
- Risks: very thin wrapper; correctness is mostly delegated to external flow-action creation paths and usecount management not shown here.
- Study notes: useful mainly as a macro/UAPI declaration example rather than for control-flow complexity.
