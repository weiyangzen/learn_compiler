# Research: sources/bpf-next/arch/parisc/math-emu/sfrem.c

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/math-emu/sfrem.c`
- Purpose: implements single-precision IEEE remainder-like behavior by repeated subtraction/normalization rather than division plus multiply-back.
- Key symbols/deps: exports `sgl_frem`; depends on `float.h` and `sgl_float.h`; key state is `opnd1_exponent`, `opnd2_exponent`, `stepcount`, and `roundup`, with invalid/underflow handling via the status macros.
- Integration/risks/study notes: dispatched for `FREM`; after normalizing operands it iteratively reduces the dividend, then chooses the nearest integer multiple and possibly flips the sign for halfway/greater-than-half cases; this routine is exact except for underflow denormalization, so its corner cases are mostly semantic rather than rounding-noise issues.
