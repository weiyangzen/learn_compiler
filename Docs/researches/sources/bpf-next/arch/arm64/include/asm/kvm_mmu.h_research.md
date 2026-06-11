# Research: sources/bpf-next/arch/arm64/include/asm/kvm_mmu.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kvm_mmu.h`
- Purpose: arm64 KVM MMU/hyp-mapping interface, covering hyp VA layout, host-to-hyp address conversion, stage-2 MMU lifecycle, cache/TLB maintenance, and helper rules for guest memory access.
- Key symbols/config: `__kern_hyp_va()`, `KVM_PHYS_SHIFT`, stage-2 init/map/unmap declarations, `__load_stage2()`, `kvm_get_vttbr()`, cache helpers `__clean_dcache_guest_page()` and `__invalidate_icache_guest_page()`, plus lock-mode differences for protected KVM.
- Integration/risk/study: depends on `mmu_context.h`, `kvm_emulate.h`, `kvm_host.h`, `kvm_pgtable.h`, `stage2_pgtable.h`; the VA-masking alternative patching and stage-2 cache/TLB ordering are the main correctness-sensitive areas.
