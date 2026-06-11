# Research: sources/bpf-next/arch/arm64/include/asm/kvm_nested.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kvm_nested.h`
- Purpose: nested virtualization helpers for translating EL2 state to EL1 views, managing nested stage-2 contexts, decoding TLBI operations, and walking guest-owned stage-1/stage-2 tables.
- Key symbols/config: `vcpu_has_nv()`, translation helpers like `translate_tcr_el2_to_tcr_el1()` and `translate_cptr_el2_to_cpacr_el1()`, `struct kvm_s2_trans`, `struct s1_walk_info/result`, `kvm_supported_tlbi_*()`, `decode_range_tlbi()`, and VNCR/TLB helpers.
- Integration/risk/study: depends on `kvm_emulate.h` and `kvm_pgtable.h`; this header concentrates nested-virt semantic translation, so the main risk is architectural mismatch between guest-visible EL2 behavior and host emulation.
