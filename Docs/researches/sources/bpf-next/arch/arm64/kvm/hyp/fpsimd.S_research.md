# Research: sources/bpf-next/arch/arm64/kvm/hyp/fpsimd.S

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/fpsimd.S`
- Purpose: tiny assembly wrappers around FPSIMD/SVE save/restore macros.
- Important symbols/config:
  `__fpsimd_save_state`, `__fpsimd_restore_state`, `__sve_restore_state`, `__sve_save_state`.
- Dependencies/integration:
  called from hyp switch code when lazily saving/restoring host or guest FP/SVE state.
- Risks:
  thin wrappers only; correctness is mostly delegated to underlying macros and caller-selected layout/arguments.
- Study notes:
  useful primarily as call targets for C code; no policy here.
