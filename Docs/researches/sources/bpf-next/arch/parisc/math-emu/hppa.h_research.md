# Research: sources/bpf-next/arch/parisc/math-emu/hppa.h

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/math-emu/hppa.h`
- Purpose: supplies low-level doubleword shift-composition macros used when moving bits across 32-bit word boundaries.
- Key symbols/deps: `Shiftdouble`, `Variableshiftdouble`, and `Variable_shift_double`.
- Integration/risks/study notes: these macros are reused heavily by extended-precision helpers in `sgl_float.h` and likely `dbl_float.h`; correctness depends on the documented range restrictions for `amount`, which are comments only and not enforced.
