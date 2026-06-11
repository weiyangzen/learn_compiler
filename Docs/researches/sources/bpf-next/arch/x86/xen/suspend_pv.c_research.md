# Research: sources/bpf-next/arch/x86/xen/suspend_pv.c

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/x86/xen/suspend_pv.c`
Purpose: PV-specific suspend plumbing for shared-info remapping, MFN/PFN conversion of Xen-provided fields, and CPU-state restore.
Key pieces: `xen_pv_pre_suspend()` pins MMU state and tears down fixed shared-info VA; `xen_pv_post_suspend()` rebuilds MFN list structures, remaps shared info, restores store/console MFNs on cancel, and refreshes `xen_cpu_initialized_map` on real resume.
Integration/risk/study: depends on Xen fixed mappings and PV MMU pinning; the PFN/MFN conversions are easy to misread and are central to correctness.
