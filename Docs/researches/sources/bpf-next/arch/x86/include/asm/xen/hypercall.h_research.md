# Research: sources/bpf-next/arch/x86/include/asm/xen/hypercall.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/asm/xen/hypercall.h`
Purpose: x86 Xen hypercall frontend, implementing calling conventions, inline wrappers, multicall builders, and SMAP-safe privileged calls. Important symbols: `_hypercall0..4`, `xen_single_call()`, `privcmd_call()`, `HYPERVISOR_*` wrappers, `MULTI_*` helpers, `DECLARE_STATIC_CALL(xen_hypercall, ...)`. Dependencies/integration: depends on Xen public interfaces, x86 asm constraints, static-call trampolines, SMAP `STAC/CLAC`, and tracing via `trace_xen_mc_entry`; this is the main bridge from Linux guest code to Xen hypervisor ABI. Risks/study notes: extremely register- and arch-sensitive; small constraint/clobber mistakes can silently corrupt calls, and PV-only wrappers are gated by `CONFIG_XEN_PV`.
