# Research: sources/bpf-next/include/xen/interface/memory.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/interface/memory.h`
- Purpose: public Xen memory hypercall ABI for reservation, exchange, physmap mapping, memory-map queries, and resource acquisition.
- Important symbols: `XENMEM_*` op numbers, `struct xen_memory_reservation`, `xen_memory_exchange`, `xen_add_to_physmap{,_range}`, `xen_mem_acquire_resource`, and `XENMAPSPACE_*` selectors.
- Dependencies/integration: relies on Xen scalar/guest-handle types and `DEFINE_GUEST_HANDLE_STRUCT`; callers pass these structs to `__HYPERVISOR_memory_op`.
- Risks: many fields are dual IN/OUT and semantically overloaded by op code; callers must initialize fields exactly as documented (`nr_exchanged` must start at zero). Some ops are arch-conditional in comments, so consumers cannot assume universal availability.
- Study notes: pay attention to GMFN/GPFN/MFN distinctions; this header uses all three and the meaning changes by command.
