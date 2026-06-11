# Research: sources/bpf-next/arch/powerpc/lib/ldstfp.S

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/ldstfp.S`
Helper routines for emulation code to read/write FPRs, Altivec VRs, and VSX VSRs, plus scalar float/double conversion helpers that preserve live register state. Key exports are `get_fpr`, `put_fpr`, optional `get_vr` / `put_vr`, optional `get_vsr` / `put_vsr` / `load_vsrn` / `store_vsrn`, and `conv_sp_to_dp` / `conv_dp_to_sp`. Risks are direct MSR manipulation to enable FP/VEC/VSX and temporary use of architectural registers like `fr0` and `vs0`.
