# Research: sources/bpf-next/include/xen/arm/interface.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/xen/arm/interface.h`
ARM Xen guest ABI types/macros: guest-handle builders, fixed-width Xen integer typedefs (`xen_pfn_t`, `xen_ulong_t`, `xen_long_t`), minimal arch shared/vcpu structs, and packed pvclock structures. Integration is public ABI shared with Xen; risks are strict layout/alignment requirements, pointer-width handling in `set_xen_guest_handle`, and the deliberate choice of 64-bit PFN-like types even for 32-bit guests.
