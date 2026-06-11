# Research: sources/bpf-next/arch/powerpc/kvm/powerpc.c

Source group: `group-000832-22cbe89061ed`
Grouped report: `Docs/researches/groups/group-000832-22cbe89061ed_research.md`

## `sources/bpf-next/arch/powerpc/kvm/powerpc.c`
- Purpose: generic PowerPC KVM core runtime: VM/vCPU lifecycle, capability negotiation, guest entry preparation, MMIO completion, PV hypercalls, register ioctls, interrupt-controller hookup, LPID allocation, and dispatch into backend `kvmppc_ops`.
- Important symbols/config: global backend pointers `kvmppc_hv_ops`/`kvmppc_pr_ops`; `kvmppc_prepare_to_enter()` is the pre-guest scheduler/request gate; `kvmppc_ld/st()` translate guest virtual accesses and handle magic-page overrides; `kvm_arch_vcpu_ioctl_run()` completes deferred MMIO/OSI/hcall/EPR state then calls `kvmppc_vcpu_run()`. Capability handling spans many `CONFIG_*` blocks.
- Dependencies: nearly every KVM PPC backend plugs in here through `kvmppc_ops`; also depends on generic KVM core, MMIO bus, memslots, hrtimers, and optional XICS/XIVE/MPIC/HV/pseries facilities.
- Integration role: this is the shared orchestration layer above backend-specific CPU/MMU/interrupt implementations.
- Risks: extremely feature-dense and compile-time fragmented. MMIO continuation for VSX/VMX is stateful across exits. Magic-page special cases alter normal translation semantics. Capability reporting is mode-dependent and easy to desynchronize from backend support.
- Study notes: mentally split the file into four themes: backend selection, guest-run loop, MMIO/load-store helpers, and ioctl/capability plumbing.
