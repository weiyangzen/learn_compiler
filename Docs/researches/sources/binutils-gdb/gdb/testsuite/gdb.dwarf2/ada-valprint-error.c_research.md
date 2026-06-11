# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/ada-valprint-error.c

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/ada-valprint-error.c`
Purpose: small data layout for value-printing error-path tests. It exposes `buffer` and a `void *fd__global` pointing at it.
Important symbols/configuration: `int buffer[] = {0,0}; void *fd__global = &buffer;`. Dependencies/integration: likely paired with DWARF that misdescribes `fd__global` as an Ada type so GDB must fail gracefully while printing. Risks/study notes: the pointer-to-array storage pattern is deliberate and easy for consumers to reinterpret incorrectly.
