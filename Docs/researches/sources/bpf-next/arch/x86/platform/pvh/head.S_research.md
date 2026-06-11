# Research: sources/bpf-next/arch/x86/platform/pvh/head.S

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/pvh/head.S`
Position-independent PVH entry path for Xen guests, handling early GDT/stack setup, relocation math, optional long-mode enablement, temporary page-table fixups, copying `pvh_start_info`, and transfer to `startup_32` or `startup_64`. Important integration points are `pvh_start_info`, `pvh_bootparams`, `xen_prepare_pvh`, and Xen ELF notes declaring the entry ABI. Risk is extreme sensitivity to loader-provided register state and relocation correctness; this file is core binary-interface code.
