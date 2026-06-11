# Research: sources/bpf-next/arch/parisc/math-emu/frnd.c

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/math-emu/frnd.c`
- Purpose: rounds single and double floating-point values to integral floating-point values according to the current FP rounding mode.
- Key symbols/deps: exports `sgl_frnd` and `dbl_frnd`; depends on `float.h`, `sgl_float.h`, `dbl_float.h`, and `cnv_float.h`; uses macros like `*_isinexact_to_fix`, `*_isone_roundbit`, `*_isone_stickybit`, `Rounding_mode()`, and inexact/invalid trap/flag helpers.
- Integration/risks/study notes: dispatched from `fpudispatch.c` for `FRND`; logic is split into exponent-large, exponent-nonnegative, and exponent-negative cases, preserving NaN/Inf handling and status bits; quad support is mentioned in comments but not implemented in visible code, so callers only have single/double coverage here.
