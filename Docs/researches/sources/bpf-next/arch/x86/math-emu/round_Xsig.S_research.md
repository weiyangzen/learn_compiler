# Research: sources/bpf-next/arch/x86/math-emu/round_Xsig.S

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/math-emu/round_Xsig.S`
Purpose: normalize or normalize-and-round a 96-bit `Xsig` helper format. Important symbols: `round_Xsig` and `norm_Xsig`, both returning signed shift count in `%eax`; `round_Xsig` also rounds up if the low word’s top bit is set. Dependencies/integration: this is support code for extended-precision helper math, separate from `FPU_REG` rounding. Risks: only up to two 32-bit left shifts are attempted in `norm_Xsig`, so callers must understand its limited normalization guarantee for very small values.
