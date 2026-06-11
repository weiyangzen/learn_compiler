# Research: sources/bpf-next/arch/x86/kvm/mmu/spte.h

Source group: `group-000938-d17f19cfe87c`
Grouped report: `Docs/researches/groups/group-000938-d17f19cfe87c_research.md`

## `sources/bpf-next/arch/x86/kvm/mmu/spte.h`
- Purpose: declares SPTE bit layout, helper predicates, and constructors used by both shadow MMU and TDP MMU code.
- Important symbols: software bits like `SPTE_MMU_PRESENT_MASK`, `SPTE_TDP_AD_*`, writable markers, MMIO generation packing, `FROZEN_SPTE`, and helpers such as `is_shadow_present_pte()`, `spte_ad_enabled()`, `is_access_track_spte()`, `check_spte_writable_invariants()`, `leaf_spte_change_needs_tlb_flush()`, and `restore_acc_track_spte()`.
- Dependencies/integration: ties generic x86 PTE bits to KVM-private software state; many helpers are consumed directly by TDP iterator/update paths and shadow page-fault handling.
- Risks: the file documents several non-obvious invariants, especially writable-state encodings and atomic-update requirements. Any new SPTE bit use must avoid overlap with A/D state, access-track saved bits, MMIO generation, and reserved-bit/L1TF mitigations.
- Study notes: this is the semantic reference for SPTE states; the long writable-state comment is essential context for later code.
