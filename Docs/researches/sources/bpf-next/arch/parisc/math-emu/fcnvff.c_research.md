# Research: sources/bpf-next/arch/parisc/math-emu/fcnvff.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/math-emu/fcnvff.c`
- Purpose: floating-to-floating conversions between single and double formats, including NaN/Inf propagation, denormal normalization, rebiasing, and rounding when reducing precision.
- Important symbols/deps: `sgl_to_dbl_fcnvff`, `dbl_to_sgl_fcnvff`, `Sgl_to_dbl_*`, `Dbl_to_sgl_*`, `Dbl_to_sgl_denormalized`, and trap/flag helpers. Risk/study notes: the double-to-single path is the interesting one because it can underflow/overflow and needs guard/sticky/odd-bit handling.
