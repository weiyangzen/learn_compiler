# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/hwcaps-bump.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/hwcaps-bump.s`
Purpose: verifies hardware-capability bumping for opcodes tied to newer features. Important symbols/config: writes to `%mcdper` and `%mwait`. Dependencies/integration: instruction parsing must also annotate architecture/hwcap requirements. Risks/study notes: warning/feature bookkeeping rather than encoding is the focus.
