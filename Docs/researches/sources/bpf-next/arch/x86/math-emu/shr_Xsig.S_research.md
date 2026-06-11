# Research: sources/bpf-next/arch/x86/math-emu/shr_Xsig.S

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/math-emu/shr_Xsig.S`
Purpose: right-shift helper for 96-bit `Xsig`. Important symbol: `shr_Xsig(Xsig *arg, unsigned nr)`, with specialized paths for `<32`, `<64`, `<96`, and larger shifts. Dependencies/integration: utility routine for multiword extended arithmetic helpers. Risks/study note: unlike `wm_shrx.S`, this routine does not return sticky/rounding information; callers needing lost-bit awareness must track it separately.
