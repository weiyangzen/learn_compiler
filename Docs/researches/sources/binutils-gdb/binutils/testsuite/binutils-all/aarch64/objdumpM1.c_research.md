# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/aarch64/objdumpM1.c

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/aarch64/objdumpM1.c`
Purpose: C-side half of an AArch64 objdump annotation/disassembly testcase. It creates live data relocations to external functions via a `.data` array of function pointers.

Important symbols/configuration: global `datum`, external `func1`..`func5`, `struct ptrs`, initialized array `fred[5]`, and `main` returning `fred[arg].fptr(...)`. Comments explain the test motivation: distinguish `.inst`-inserted instruction words from data words that are eligible for symbolic annotation.

Integration role: compiled and linked with `objdumpM2.c` to produce an object/binary with callable function pointers in data for objdump symbol annotation behavior. The non-constant runtime index keeps the array live.

Risks/study notes: `fred[arg]` is unchecked and only acceptable because this is a crafted test, not production code. The interesting part is emitted relocation/data shape, not runtime safety.
