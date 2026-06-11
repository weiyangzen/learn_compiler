# Research: sources/bpf-next/arch/parisc/math-emu/sfadd.c

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/math-emu/sfadd.c`
- Purpose: implements single-precision floating-point addition with full IEEE-style exceptional-case handling, denormal support, normalization, rounding, and trap/flag generation.
- Key symbols/deps: exports `sgl_fadd`; depends on `float.h` and `sgl_float.h`; core helpers include `Sgl_right_align`, `Sgl_subtract_withextension`, `Ext_*` rounding bits, normalization macros, and status register helpers.
- Integration/risks/study notes: `fpudispatch.c` uses this for `FADD` and parts of multi-op emulation; the code is structured around sign/magnitude compare, zero/denormal fast paths, then add-vs-subtract magnitude flows, with a dense normalization/underflow tail; study the `save` XOR sign test and `round:`/`underflow:` labels together, because they encode most subtle behavior.
