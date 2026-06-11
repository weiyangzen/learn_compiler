# Research: sources/bpf-next/arch/powerpc/kvm/book3s_32_sr.S

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_32_sr.S`
- Purpose: 32-bit Book3S assembly helpers/macros to swap segment/BAT state when entering or exiting a PR guest.
- Important symbols/config:
  - `LOAD_GUEST_SEGMENTS` loads all 16 guest SRs from shadow vcpu and clears all BATs.
  - `LOAD_HOST_SEGMENTS` restores host BATs from `BATS`, restores some SR space directly, temporarily enables `MSR_DR` to call `switch_mmu_context`, then disables paging again.
- Dependencies/integration:
  - Assumes a detailed register/save-area convention documented in comments.
  - Used from 32-bit Book3S entry/exit assembly, not standalone.
- Risks:
  - Mixed real-mode / paged-mode transition in exit path is delicate.
  - Host restore path depends on global `BATS` storage and `switch_mmu_context()` semantics.
- Study notes:
  - This file is mostly about preserving host execution context while guest shadow SRs are active.
