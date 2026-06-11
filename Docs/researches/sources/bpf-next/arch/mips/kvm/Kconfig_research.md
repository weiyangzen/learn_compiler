# Research: sources/bpf-next/arch/mips/kvm/Kconfig

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kvm/Kconfig`
- Purpose: Kconfig entrypoints for MIPS virtualization/KVM support.
- Important symbols/config: `VIRTUALIZATION`, `KVM`, and `KVM_MIPS_DEBUG_COP0_COUNTERS`. `KVM` depends on `CPU_SUPPORTS_VZ` and `MIPS_FP_SUPPORT`, and selects generic KVM helpers such as `KVM_COMMON`, `KVM_MMIO`, and `HAVE_KVM_READONLY_MEM`.
- Dependencies/integration: ties MIPS KVM into common `virt/kvm/Kconfig`; debug counters feed `stats.c`.
- Risks/study notes: hard dependency on FP support means no KVM build without host FPU support. `KVM_MIPS_DEBUG_COP0_COUNTERS` is observability-only but can add runtime overhead.
