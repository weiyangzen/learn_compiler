# Research: sources/bpf-next/arch/x86/include/asm/kvm_host.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/kvm_host.h`
- Purpose: master x86 KVM host-side ABI/internal header. It defines core constants, request bits, MMU roles/state, vCPU/VM arch state, Hyper-V/Xen subcontexts, APIC/MMU/PMU bookkeeping, and the `kvm_x86_ops` / `kvm_x86_nested_ops` callback surface used by vendor backends.
- Key symbols/config: `KVM_MAX_VCPUS`, `KVM_VCPU_ID_RATIO`, `KVM_REQ_*`, CR reserved-bit masks, page-fault error masks, `union kvm_mmu_page_role`, `union kvm_mmu_extended_role`, `struct kvm_mmu`, `struct kvm_pmc`, `struct kvm_pmu`, `struct kvm_vcpu_arch`, `struct kvm_arch`, `struct kvm_x86_ops`, `EMULTYPE_*`. Many fields are gated by `CONFIG_KVM_*`, `CONFIG_X86_64`, `CONFIG_HYPERV`, `CONFIG_KVM_XEN`, `CONFIG_KVM_SMM`.
- Dependencies/integration: pulls in broad kernel/x86 infrastructure plus Hyper-V headers, and depends on `kvm_page_track.h`, `kvm_vcpu_regs.h`, `msr-index.h`, `mtrr.h`, etc. This is the structural contract between common KVM code and Intel/AMD vendor modules via static calls from `asm/kvm-x86-ops.h`.
- Risks: very high coupling and layout sensitivity. Bitfields (`kvm_mmu_page_role`, `orc-like` packed state, PMU bitmaps) can break logic if reordered; request-bit allocation must stay unique; config-gated members alter layout; comments note overflow risks in `gfn_write_track`; many helper macros encode ABI or architectural invariants.
- Study notes: read top-down by subsystem: request bits -> MMU roles -> PMU -> Hyper-V/Xen -> `kvm_vcpu_arch` -> `kvm_arch` -> `kvm_x86_ops` -> exported helpers. The comments around MMU role reuse, emulation flags, APICv inhibits, and nested-run semantics carry the most design intent.
