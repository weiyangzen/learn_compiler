# Research: sources/binutils-gdb/gold/testsuite/x86_64_mov_to_lea.sh

Source group: `group-000450-309a7da3b4a1`
Grouped report: `Docs/researches/groups/group-000450-309a7da3b4a1_research.md`

## `sources/binutils-gdb/gold/testsuite/x86_64_mov_to_lea.sh`
- Purpose: shell oracle for the `mov`-to-`lea` x86-64 relaxation tests; it exits on first mismatch via `set -e`.
- Important symbols/configuration: 32 `grep -q` checks over `x86_64_mov_to_lea{1..16}.stdout`, expecting `lea ...(%rip)` for cases 1-6, 9-10, 13-14 and `mov ...(%rip)` for 7-8, 11-12, 15-16; it checks both `%rax`/`%r26` and `%eax`/`%r26d`.
- Dependencies: POSIX `sh`, `grep`, and pre-generated disassembly/stdout files from the testsuite.
- Integration role: validates linker output formatting/semantics after assembly+link+disassembly, specifically whether GOTPCREL references were relaxed or preserved.
- Risks: tightly coupled to disassembler text formatting, lowercase hex, spacing width, and sign conventions (`lea` regex expects negative displacements, `mov` expects positive-looking offsets).
- Study notes: this file is the quickest map of intended behavior across the numbered `.s` inputs.
