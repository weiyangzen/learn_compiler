# Research: sources/bpftrace/src/stdlib/include/asm-generic/bitsperlong.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm-generic/bitsperlong.h`
Purpose: defines `__BITS_PER_LONG` and `__BITS_PER_LONG_LONG` fallback macros for generic UAPI consumers. Important symbols/configuration: compiler-macro-based width detection with a default-to-32 fallback. Dependencies: only preprocessor/compiler builtins. Integration: foundational width metadata for many subsequent Linux type/layout headers in the embedded stdlib. Risks/study notes: a wrong long-width here cascades into structure layout and type-size bugs across the include tree.
