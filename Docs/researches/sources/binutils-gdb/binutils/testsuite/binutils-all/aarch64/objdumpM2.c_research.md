# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/aarch64/objdumpM2.c

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/aarch64/objdumpM2.c`
Purpose: companion definitions for `func1`..`func5` used by `objdumpM1.c`. It supplies simple arithmetic bodies so the linker can resolve the function-pointer table.

Important symbols/configuration: five one-line functions with distinct multiplication factors. No globals or special sections.

Integration role: enables a linked test image with resolved function symbols for objdump annotation/disassembly checks. The code bodies are trivial; symbol presence is what matters.

Risks/study notes: essentially none beyond keeping the functions distinct enough to avoid identical-code folding in some build modes.
