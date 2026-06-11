# Research: sources/bpf-next/arch/x86/include/asm/xen/hypervisor.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/asm/xen/hypervisor.h`
Purpose: small Xen guest runtime header exposing shared boot structures, CPUID-base detection, lazy mode state, and a few config-dependent hooks. Important symbols: `HYPERVISOR_shared_info`, `xen_start_info`, `xen_cpuid_base()`, `enum xen_lazy_mode`, `enter_lazy()`, `leave_lazy()`, `xen_sanitize_proc_cap_bits()`. Dependencies/integration: relies on processor/bug helpers and Xen start/shared-info structures; used by Xen guest boot, CPU hotplug, PVH init, and batched MMU/CPU update paths. Risks/study notes: lazy-mode bookkeeping is per-CPU and guarded by `BUG_ON`, so misuse is logic-fatal rather than recoverable.
