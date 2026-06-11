# Research: sources/bpf-next/arch/x86/xen/xen-ops.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/x86/xen/xen-ops.h`
Purpose: umbrella internal Xen/x86 interface header declaring lifecycle, MMU, time, SMP, PMU, suspend, and hypercall helpers shared across this subtree.
Key pieces: prototypes for Xen boot/MMU/time/SMP/PMU APIs; `struct xen_common_irq`; multicall batching helpers `xen_mc_batch()`/`xen_mc_issue()`; feature-guarded inline stubs for config-dependent pieces.
Integration/risk/study: central map of subsystem boundaries; good entry point for tracing call graph and config guards such as `CONFIG_XEN_HAVE_VPMU`, `CONFIG_PARAVIRT_SPINLOCKS`, `CONFIG_SMP`, and PV/HVM splits.
