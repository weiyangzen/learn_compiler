# Research: sources/binutils-gdb/gnulib/import/m4/float_h.m4

Source group: `group-000422-6d3855fe900a`
Grouped report: `Docs/researches/groups/group-000422-6d3855fe900a_research.md`

## `sources/binutils-gdb/gnulib/import/m4/float_h.m4`
Purpose: decides whether gnulib must generate `<float.h>` and/or patch long-double conversion issues. Important outputs are `GL_GENERATE_FLOAT_H`, `REPLACE_FLOAT_LDBL`, `REPLACE_ITOLD`; dependencies include compiler/host detection and a runtime probe for the glibc SPARC64 `int -> long double` bug. Integration role: drives wrapper generation for `float.in.h` and conditional inclusion of `float.c` / `itold.c`. Risks/study notes: host/CPU heuristics are substantial, especially around FreeBSD/DragonFly x86 and Linux PowerPC; some choices are compile-time architecture guesses, not direct functional proof.
