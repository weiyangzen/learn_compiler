# Research: sources/bpf-next/arch/parisc/math-emu/fcnvxf.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/math-emu/fcnvxf.c`
- Purpose: signed fixed-point to floating-point conversions for 32-bit and 64-bit signed integers into single/double outputs.
- Important symbols/deps: `sgl_to_sgl_fcnvxf`, `sgl_to_dbl_fcnvxf`, `dbl_to_sgl_fcnvxf`, `dbl_to_dbl_fcnvxf`, sign extraction via `Int_negate`/`Dint_negate`, `Find_ms_one_bit`, and inexact rounding helpers. Risk/study notes: the sign/magnitude conversion and special `-2**63` style cases are handled through bit-position logic rather than separate wide arithmetic, so macro expansion is important when auditing edge cases.
