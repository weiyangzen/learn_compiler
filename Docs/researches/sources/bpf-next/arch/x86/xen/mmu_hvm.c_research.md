# Research: sources/bpf-next/arch/x86/xen/mmu_hvm.c

Source group: `group-000955-3f019cfa9839`
Grouped report: `Docs/researches/groups/group-000955-3f019cfa9839_research.md`

## `sources/bpf-next/arch/x86/xen/mmu_hvm.c`
- Purpose: HVM-only MMU hooks, mainly for pagetable teardown notification and vmcore filtering.
- Important symbols: `xen_hvm_exit_mmap()`, `is_pagetable_dying_supported()`, `xen_hvm_init_mmu_ops()`, and optional `xen_vmcore_cb`.
- Behavior: probes for `HVMOP_pagetable_dying` support and, if available, wires `pv_ops.mmu.exit_mmap` so Xen is notified when a process page table dies. In crash-dump builds, registers a vmcore callback that filters out Xen mmio-dm pages.
- Dependencies/integration: HVM hypercalls and optional vmcore infrastructure.
- Risks: the pagetable-dying hypercall is feature-probed by issuing a dummy op; failures only disable the optimization, but callers rely on correct probing.
- Study notes: small file, but it explains why HVM MMU cleanup differs from PV.
