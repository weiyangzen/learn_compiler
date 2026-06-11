# Research: sources/bpf-next/arch/parisc/math-emu/sfsub.c

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/math-emu/sfsub.c`
- Purpose: implements single-precision subtraction; structurally mirrors `sfadd.c` but flips infinity/sign and add/sub magnitude decisions for subtraction semantics.
- Key symbols/deps: exports `sgl_fsub`; depends on `float.h` and `sgl_float.h`; uses the same extension-based alignment/rounding helpers as addition, with different sign handling (`Sgl_invert_sign`, `save >= 0` branch meaning magnitude subtraction).
- Integration/risks/study notes: dispatched for `FSUB` and used in multi-op subtraction paths; because it parallels `sfadd.c` closely, it is a good candidate for paired study, and also carries the same maintenance risks around duplicated normalization and underflow logic.
