# Research: sources/elfutils/tests/manyfuncs.c

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/manyfuncs.c`
Purpose: source generator for an ELF with 64K+ functions/sections/symbols. Important symbols: macro tower `A`..`E` expands to 2 × 8^5 functions, each placed in its own named section via `__attribute__((section(".name")))`; `main` calls every generated function so the linker keeps them. Dependencies: only the compiler/linker, no elfutils APIs. Integration role: stress fixture for large section/symbol-index handling in later tests or tools. Risks/study notes: compile/link time and object size are intentionally extreme; heavy macro generation makes debugging and diagnostics poor.
