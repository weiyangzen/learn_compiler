# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_adapter.h

Source group: `group-002494-ec8cf0a4eb8f`
Grouped report: `Docs/researches/groups/group-002494-ec8cf0a4eb8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_adapter.h`
- Purpose: defines the shared adapter object used by `ice_adapter.c` and PFs.
- Important symbols/configuration: `struct ice_port_list` wraps a `list_head` plus mutex; `struct ice_adapter` contains `refcount`, PTP/TxQ context spinlocks, `ctrl_pf`, shared port list, and cached 64-bit `index`.
- Dependencies: forward-declares `struct pci_dev` and `struct ice_pf`; includes refcount/spinlock types.
- Integration role: provides a compact shared-resource container for per-adapter, not per-PF, state.
- Risks: no independent cleanup hooks beyond `ice_adapter_put()`, so callers must pair references correctly.
- Study notes: comments make it clear which locks protect hardware register classes, which is useful when tracing PTP or queue-context code elsewhere.
