# Research: sources/binutils-gdb/gas/testsuite/gas/i386/evex.s

Source group: `group-000237-b924295a2fc2`
Grouped report: `Docs/researches/groups/group-000237-b924295a2fc2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/evex.s`
- Purpose: low-level EVEX encoding test using `.insn` and raw `.byte` sequences rather than only named mnemonics.
- Important symbols/config: `_start`; `.insn EVEX.LIG.F3/F2.0F.W{0,1}` forms, explicit `{rd-sae}`, and two raw `.byte` encodings embedded for direct comparison.
- Dependencies/integration: validates generic `.insn` EVEX descriptor parsing and emission, independent of mnemonic aliases. This is closer to encoder ABI than normal mnemonic tests.
- Risks/study notes: coverage is small but high-value; if mnemonic tables regress, this file can still isolate lower-level `.insn` behavior.
