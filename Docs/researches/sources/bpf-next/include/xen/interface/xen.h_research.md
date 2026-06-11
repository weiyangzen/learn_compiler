# Research: sources/bpf-next/include/xen/interface/xen.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/interface/xen.h`
- Purpose: core Xen guest ABI header: hypercall numbers, virtual interrupt numbers, MMU/MMUEXT command definitions, shared-memory structures, boot `start_info`, and common domain types.
- Important symbols: `__HYPERVISOR_*` vector numbers, `VIRQ_*`, `MMU_*`, `MMUEXT_*`, `VMASST_*`, `domid_t` reserved IDs, `struct mmu_update`, `multicall_entry`, `vcpu_time_info`, `vcpu_info`, `shared_info`, `start_info`, `dom0_vga_console_info`, `tmem_op`.
- Dependencies/integration: foundational include for most Xen public headers; arch-specific pieces come from `<asm/xen/interface.h>`.
- Risks: this is the main ABI surface, and many comments encode required sequencing rules, especially for page-table construction/pinning. Shared structs such as `shared_info` and `start_info` are layout-sensitive across guest/hypervisor boundary.
- Study notes: the long MMU comments are essential, not optional documentation; they explain legal update patterns.
