# Research: sources/bpf-next/arch/arm64/kvm/Kconfig

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kvm/Kconfig`
Purpose: Kconfig surface for arm64 KVM. It defines `VIRTUALIZATION`, `KVM`, and arm64-specific debug/tracing options such as `PTDUMP_STAGE2_DEBUGFS`, `NVHE_EL2_DEBUG`, `NVHE_EL2_TRACING`, `PKVM_DISABLE_STAGE2_ON_PANIC`, and `PKVM_STACKTRACE`, with clear dependencies on `DEBUG_FS`, `TRACING`, `FTRACE`, and protected KVM debug modes. Integration role is feature gating for the entire arm64 KVM tree. Risks are configuration-driven: several options explicitly trade security or production safety for observability during EL2 development.
