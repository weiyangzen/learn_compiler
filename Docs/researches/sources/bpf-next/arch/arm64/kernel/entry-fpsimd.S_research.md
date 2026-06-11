# Research: sources/bpf-next/arch/arm64/kernel/entry-fpsimd.S

Source group: `group-000731-73a26e393be9`
Grouped report: `Docs/researches/groups/group-000731-73a26e393be9_research.md`

## `sources/bpf-next/arch/arm64/kernel/entry-fpsimd.S`
Purpose: assembly save/restore primitives for FPSIMD, SVE, and SME architectural state.

Important symbols/configuration:
- Base FPSIMD: `fpsimd_save_state`, `fpsimd_load_state`.
- SVE (`CONFIG_ARM64_SVE`): `sve_save_state`, `sve_load_state`, `sve_get_vl`, `sve_set_vq`, `sve_flush_live`.
- SME (`CONFIG_ARM64_SME`): `sme_get_vl`, `sme_set_vq`, `sme_save_state`, `sme_load_state`.

Dependencies:
- Macro-heavy implementation from `asm/fpsimdmacros.h`.
- Called by higher-level FPSIMD/SVE/SME management code, including syscall transition code in `entry-common.c`.

Integration role:
- These are the lowest-level ABI-preserving state movers used during context switch, signal handling, and lazy vector-state management.

Risks:
- Buffer format/layout is implicit in macros and callers; assembly and C structure definitions must stay aligned.
- `sve_flush_live()` assumes VQ already configured by caller.

Study notes:
- Very thin wrappers; most semantics live in macros and callers rather than this file itself.
