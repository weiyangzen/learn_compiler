# Research: sources/bpf-next/arch/x86/include/asm/xen/interface_64.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/asm/xen/interface_64.h`
Purpose: 64-bit x86 Xen ABI supplement defining selectors, hypervisor virtual ranges, segment-base ops, iret/sysret semantics, register layout, and callback representation. Important symbols: `FLAT_*`, `SEGBASE_*`, `VGCF_in_syscall`, `struct iret_context`, `struct cpu_user_regs`, `xen_pfn_to_cr3()`. Dependencies/integration: included from `interface.h` for 64-bit guests; drives low-level return paths and vCPU state save/restore semantics. Risks/study notes: comments encode subtle syscall/iret return rules and segmented-context behavior; those rules matter for signal, entry, and PV return correctness.
