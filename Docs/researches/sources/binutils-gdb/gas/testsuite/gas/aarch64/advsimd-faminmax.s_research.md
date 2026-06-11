# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-faminmax.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-faminmax.s`
- Purpose: positive test for valid `famax` / `famin` vector forms plus explicit reserved-encoding probes.
- Important symbols/configuration: legal combinations over `.4h`, `.8h`, `.2s`, `.4s`, `.2d`; raw `.inst` lines mark reserved `Q=0, sz=1` encodings.
- Dependencies: assembler parser and disassembler/decoder behavior for reserved encodings.
- Integration role: complements the illegal file by covering accepted forms and reserved instruction words.
- Risks: reserved `.inst` values bypass parser validation, so they primarily test decode/objdump paths rather than mnemonic acceptance.
- Study notes: comments make the reserved-bit intent explicit.
