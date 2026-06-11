# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/vxworks-pic.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/vxworks-pic.s`
Purpose: PIC relocation syntax test for VxWorks GOT symbols. Important symbols/config: `__GOTT_BASE__`, `__GOTT_INDEX__`, `__GOT_BASE__` in both load and `sethi/or` forms. Dependencies/integration: platform-specific relocation/symbol-name handling. Risks/study notes: target-ABI compatibility rather than generic SPARC syntax.
