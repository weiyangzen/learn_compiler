# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/bfin/unknown-mode.s

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/bfin/unknown-mode.s`
Purpose: Blackfin disassembly negative testcase. It injects four bytes documented as a valid instruction except for an intentionally invalid mode nibble.

Important symbols/configuration: `.byte` sequence with comment naming the intended near-match instruction and invalid mode `0xf`. No labels or directives beyond `.text`.

Integration role: ensures the BFIN decoder rejects malformed mode combinations instead of decoding a near miss. Good negative coverage for instruction subfield validation.

Risks/study notes: raw-byte tests depend on external expected output for exact failure classification.
