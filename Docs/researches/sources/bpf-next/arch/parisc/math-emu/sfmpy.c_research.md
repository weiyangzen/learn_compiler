# Research: sources/bpf-next/arch/parisc/math-emu/sfmpy.c

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/math-emu/sfmpy.c`
- Purpose: implements single-precision floating-point multiply with NaN/Inf/zero handling, denormal normalization, shift-add mantissa multiplication, and final rounding/exceptions.
- Key symbols/deps: exports `sgl_fmpy`; depends on `float.h` and `sgl_float.h`; notable helpers are `Sgl_leftshiftby4`, `Sbit28..31`, `Sgl_setoverflow`, `Sgl_denormalize`, and status-register macros.
- Integration/risks/study notes: used both directly for `FMPY` and indirectly inside multi-op/fused op code; the mantissa product is accumulated four bits at a time with explicit guard/sticky tracking, which is simpler than hardware FMAs but easy to regress if refactored.
