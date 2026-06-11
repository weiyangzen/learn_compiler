# Research: sources/bpf-next/arch/parisc/math-emu/sfsqrt.c

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/math-emu/sfsqrt.c`
- Purpose: computes single-precision square root in software, including NaN/Inf/negative checks and inexact rounding.
- Key symbols/deps: exports `sgl_fsqrt`; depends on `float.h` and `sgl_float.h`; uses a bit-by-bit root construction loop over `newbit`/`sum`, plus rounding-mode checks and `Set_inexactflag`.
- Integration/risks/study notes: dispatched for `FSQRT`; the algorithm is compact but lightly documented, with comments explicitly saying explanation is missing, so this is a file where re-deriving the root-construction method from the loop is worthwhile before modifying it.
