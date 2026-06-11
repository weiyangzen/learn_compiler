# Research: sources/binutils-gdb/gold/testsuite/i386_mov_to_lea.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/i386_mov_to_lea.sh`
Purpose: oracle for x86 GOT `mov`→`lea` relaxation. It greps eight stdout dumps for expected `lea` or non-relaxed `mov` forms; integration is disassembly-based validation across visibility/symbol variants. Risk/study: regexes hardcode AT&T syntax and objdump spacing.
