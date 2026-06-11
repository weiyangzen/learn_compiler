# Research: sources/bpf-next/arch/parisc/math-emu/fcnvfu.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/math-emu/fcnvfu.c`
- Purpose: rounded floating-point to unsigned fixed-point conversions for 32-bit and 64-bit destinations from both single and double sources.
- Important symbols/deps: `sgl_to_sgl_fcnvfu`, `sgl_to_dbl_fcnvfu`, `dbl_to_sgl_fcnvfu`, `dbl_to_dbl_fcnvfu`, plus `Suint_*`, `Duint_*`, `Sgl_isinexact_to_unsigned`, `Dbl_isinexact_to_unsigned`. Risk/study notes: negative inputs saturate to zero with invalid signaling rather than wrapping; rounding mode handling is duplicated across four variants.
