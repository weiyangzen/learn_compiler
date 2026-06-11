# Research: sources/binutils-gdb/gas/testsuite/gas/alpha/elf-usepv-1.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/alpha/elf-usepv-1.s`
Purpose: positive `.usepv` directive coverage. Important symbols/config: `.usepv foo, no` and `.usepv bar, std` attached to local labels. Dependencies: Alpha ELF procedure value metadata handling. Integration role: validates accepted `.usepv` policy keywords on symbol definitions. Risks/study: behavior is metadata-only; no relocation or codegen diversity beyond `nop`.
