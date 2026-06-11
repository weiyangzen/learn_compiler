# Research: sources/bpf-next/arch/parisc/math-emu/sfcmp.c

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/math-emu/sfcmp.c`
- Purpose: implements single-precision compare and writes the result through the FP status C-bit/condition machinery.
- Key symbols/deps: exports `sgl_fcmp`; depends on `float.h` and `sgl_float.h`; uses condition helpers from `float.h` (`Equal`, `Lessthan`, `Greaterthan`, `Unordered`, `Exception`) and `Set_status_cbit`.
- Integration/risks/study notes: `fpudispatch.c` wraps this with `update_status_cbit()` to emulate PA83/PA89/PA2.0 compare queues; NaN handling is split between signaling-invalid behavior and unordered compares, while signed-zero equality is handled explicitly, so this file is small but architecturally important.
