# Research: sources/bpf-next/arch/x86/include/asm/xen/interface.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/asm/xen/interface.h`
Purpose: primary x86 Xen public guest ABI header, covering guest-handle types, trap tables, shared-info layout, vCPU guest context, PMU context, and emulated-instruction prefixing. Important symbols: `DEFINE_GUEST_HANDLE*`, `set_xen_guest_handle`, `struct trap_info`, `struct arch_shared_info`, `struct vcpu_guest_context`, `struct xen_pmu_arch`, `XEN_CPUID`. Dependencies/integration: includes arch-specific 32/64 subheaders and `pvclock-abi`; consumed by both guest kernel code and userspace/hypervisor-facing tooling. Risks/study notes: structure layout is ABI-critical, with conditional fields and packed semantics; guest-handle behavior differs between Xen-internal and non-`__XEN__` builds.
