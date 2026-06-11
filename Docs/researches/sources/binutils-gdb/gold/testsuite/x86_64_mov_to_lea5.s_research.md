# Research: sources/binutils-gdb/gold/testsuite/x86_64_mov_to_lea5.s

Source group: `group-000450-309a7da3b4a1`
Grouped report: `Docs/researches/groups/group-000450-309a7da3b4a1_research.md`

## `sources/binutils-gdb/gold/testsuite/x86_64_mov_to_lea5.s`
- Purpose: 32-bit subword variant of the mov-to-lea test using an addend.
- Important symbols/configuration: hidden global `foo`; `_start` uses `movl foo@GOTPCREL+4(%rip), %eax` and `%r26d`.
- Dependencies: x86-64 assembler support for `@GOTPCREL+4` and 32-bit destination registers.
- Integration role: probes whether relaxation is still valid when only the low 32 bits are referenced and the relocation has a `+4` addend.
- Risks: narrower register width may intentionally block some relaxations in other numbered cases; the harness distinguishes 32-bit outputs separately.
- Study notes: this is the first visible case where operand width and addend matter, not just symbol visibility.
