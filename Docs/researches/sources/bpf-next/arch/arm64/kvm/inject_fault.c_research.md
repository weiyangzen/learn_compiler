# Research: sources/bpf-next/arch/arm64/kvm/inject_fault.c

Source group: `group-000738-71a774e448f6`
Grouped report: `Docs/researches/groups/group-000738-71a774e448f6_research.md`

## `sources/bpf-next/arch/arm64/kvm/inject_fault.c`
- Purpose: injects synchronous aborts, undefined exceptions, SErrors, and exclusive/atomic faults into guests, including nested virtualization routing.
- Important symbols: `exception_target_el()` selects EL1 vs EL2 delivery for NV guests; `inject_abt64()` / `inject_abt32()` build architecturally appropriate abort state; `kvm_inject_sea()`, `kvm_inject_dabt_excl_atomic()`, `kvm_inject_serror_esr()` are main public entry points.
- Nested behavior: many decisions depend on `vcpu_has_nv()`, `is_nested_ctxt(vcpu)`, `HCR_EL2`, `HCRX_EL2`, `SCTLR2_EL1/EL2`; nested-targeted faults may be delegated with `kvm_inject_nested_*`.
- Architecture details: handles FEAT_DoubleFault2 effects (`EASE`, `NMEA`, `TMEA`), S1PTW-derived fault levels, AArch32 versus AArch64 ESR/FSR formats, and masked/unmasked SError delivery semantics.
- Dependencies: KVM nested helpers, ESR macros, guest sysreg accessors, pending-exception helpers, and fault syndrome helpers.
- Integration role: common backend used by MMIO/MMU/fault paths when KVM needs to synthesize architecturally plausible guest exceptions instead of exiting to userspace.
- Risks: this code encodes subtle routing rules for EL0/EL1/EL2 and nested guests; wrong target EL or ESR format would be guest-visible architectural breakage.
- Study notes: start with `exception_target_el()` and the `*_esr_elx`/`*_far_elx` helpers. Many later decisions reduce to “which EL should observe the injected fault?”
