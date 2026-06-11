# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-unwind.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-unwind.s`
Section-type regression test: explicitly creates `.eh_frame,"a",@unwind`, emits a word, then re-enters `.eh_frame` without attributes and emits another word to ensure the unwind section type persists. There are no executable symbols; this file targets assembler section bookkeeping rather than instruction handling. Risk is ELF metadata-specific, and the test is intentionally narrow.
