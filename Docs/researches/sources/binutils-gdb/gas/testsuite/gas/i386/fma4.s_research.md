# Research: sources/binutils-gdb/gas/testsuite/gas/i386/fma4.s

Source group: `group-000237-b924295a2fc2`
Grouped report: `Docs/researches/groups/group-000237-b924295a2fc2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/fma4.s`
- Purpose: tests AMD FMA4 four-operand encodings, including packed and scalar variants with register and memory operands.
- Important symbols/config: `_start`; four explicit operands in AT&T syntax, both 256-bit and 128-bit cases, plus a few nontrivial indexed memory examples.
- Dependencies/integration: exercises the distinct FMA4 parser/encoder path, which differs materially from FMA3’s destructive-destination model.
- Risks/study notes: no Intel-syntax half here; useful for distinguishing FMA4 operand semantics from FMA3 when reading GAS instruction tables.
