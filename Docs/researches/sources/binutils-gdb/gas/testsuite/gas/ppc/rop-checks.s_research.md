# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/rop-checks.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/rop-checks.s`
Purpose: negative-ish range check suite for hash-based ROP-protection instructions. Symbols/config: `hashst/hashchk/hashstp/hashchkp` with offsets `8/0/-12/-520`. Integration role: likely tests legal/illegal stack-offset constraints. Risks/study: compare with positive `rop.s` values to infer allowed range.
