# Research: sources/bpf-next/arch/arm64/include/asm/kvm_host.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kvm_host.h`
- Purpose: main arm64 KVM host-side type and helper header, defining VM/vCPU/MMU context structures, sysreg numbering, feature flags, hyp-call wrappers, and many small policy helpers.
- Key symbols/config: large structs `kvm_s2_mmu`, `kvm_arch`, `kvm_vcpu_arch`, `kvm_cpu_context`, `kvm_host_data`; flag machinery (`VCPU_*`, `PENDING_EXCEPTION`, `EXCEPT_*`), sysreg enum `vcpu_sysreg`, hyp-call macros `kvm_call_hyp*`, and feature helpers like `kvm_has_feat()` and `vcpu_has_feature()`.
- Integration/risk/study: this is the structural backbone for arm64 KVM and depends on most of the KVM subheaders plus VGIC/timer/PMU subsystems; key risks are layout coupling with assembly/VNCR offsets, flag races, and the distinction between memory-backed sysregs and live CPU state.
