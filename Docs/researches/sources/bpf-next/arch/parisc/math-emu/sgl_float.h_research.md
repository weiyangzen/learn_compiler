# Research: sources/bpf-next/arch/parisc/math-emu/sgl_float.h

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/math-emu/sgl_float.h`
- Purpose: macro library implementing single-precision data access, classification, normalization, rounding, overflow/underflow shaping, and the “single-extended” 2-word format used by fused multiply-add code.
- Key symbols/deps: wraps `float.h`/`hppa.h` primitives into `Sgl_*` operations and `Sglext_*` extended helpers; defines pointer copy macros, NaN/infinity constructors, `Sgl_normalize`, `Sgl_denormalize`, `Sgl_setoverflow`, and many shift/add/subtract helpers.
- Integration/risks/study notes: nearly every single-precision source file depends on this header, so it is effectively the implementation substrate rather than just declarations; heavy macro indirection and mutating lvalue parameters make call-site reasoning hard, and `Sglext_denormalize`’s use of `DBL_P` stands out as something worth verifying during deeper review.
