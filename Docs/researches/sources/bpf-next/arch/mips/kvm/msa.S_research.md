# Research: sources/bpf-next/arch/mips/kvm/msa.S

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kvm/msa.S`
- Purpose: assembly save/restore helpers for MIPS SIMD Architecture state, including full vector state, upper-half restore, and MSACSR restore.
- Important symbols/config: `__kvm_save_msa`, `__kvm_restore_msa`, `__kvm_restore_msa_upper`, `__kvm_restore_msacsr`; `kvm_restore_msa_upper` macro handles 32-bit/64-bit and endian variants.
- Dependencies/integration: tied to VCPU FPR/MSA layout via offsets, and used by aux-state management in `mips.c`.
- Risks/study notes: like FCSR restore, `__kvm_restore_msacsr` has a fixed instruction-offset contract with the die notifier. Upper-half restore is optimized for the case where lower FPU state is already live.
