# Research: sources/bpf-next/arch/x86/kvm/mmu/spte.c

Source group: `group-000938-d17f19cfe87c`
Grouped report: `Docs/researches/groups/group-000938-d17f19cfe87c_research.md`

## `sources/bpf-next/arch/x86/kvm/mmu/spte.c`
- Purpose: defines SPTE construction and global SPTE mask initialization for KVM shadow/TDP MMUs, including MMIO SPTE encoding and access-tracking support.
- Important symbols: global masks like `shadow_*`, `kvm_mmu_spte_module_init()`, `make_mmio_spte()`, `spte_needs_atomic_update()`, `make_spte()`, `make_small_spte()`, `make_huge_spte()`, `make_nonleaf_spte()`, `mark_spte_for_access_track()`, and mask setup helpers such as `kvm_mmu_set_ept_masks()` and `kvm_mmu_reset_all_pte_masks()`.
- Dependencies/integration: depends on host CPU capabilities, PAT/E820/MTRR-like MMIO classification, vendor hooks (`kvm_x86_ops.get_mt_mask`), dirty logging, NX hugepage mitigation, fast page faults, and the SPTE layout contract in `spte.h`.
- Risks: SPTE encoding is architecture-sensitive and bit-budget constrained; MMIO caching can be disabled by multiple safety checks; wrong mask combinations can create false MMIO hits, reserved-bit issues, or L1TF exposure. `make_spte()` also embeds many policy decisions in one function.
- Study notes: this file is the “what bits mean” implementation; pair it with `spte.h` before reading TDP mutation code.
