# Research: sources/bpf-next/arch/parisc/math-emu/fcnvuf.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/math-emu/fcnvuf.c`
- Purpose: unsigned fixed-point to floating-point conversions for 32-bit and 64-bit sources into single/double outputs.
- Important symbols/deps: `sgl_to_sgl_fcnvuf`, `sgl_to_dbl_fcnvuf`, `dbl_to_sgl_fcnvuf`, `dbl_to_dbl_fcnvuf`, `Find_ms_one_bit`, `Sgl_roundnearest_from_suint/duint`, `Dbl_roundnearest_from_duint`. Risk/study notes: normalization is done by locating the MSB and left-justifying the integer source; only the narrower output paths need meaningful inexact rounding.
