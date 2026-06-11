# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-imgrel.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-imgrel.s`
Purpose: validates `@rva` and `@imgrel` reloc expressions in 64-bit mode. Important items: immediate, arithmetic, memory-reference, and data-emission uses against `Text`, `Data`, `.`, and external `Xtrn`. Dependencies: COFF/PE-style relocation syntax. Integration role: relocation parsing and fixup generation test. Risks/study notes: good file for learning the difference between load-time image-relative references and section-local arithmetic.
