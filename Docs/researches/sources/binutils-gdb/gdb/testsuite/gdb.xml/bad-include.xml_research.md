# Research: sources/binutils-gdb/gdb/testsuite/gdb.xml/bad-include.xml

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/bad-include.xml`
Purpose: invalid target description include case. Important symbols/config: `<xi:include href="nonexistent.xml"/>`. Dependencies/role: tests XML include error reporting for missing files. Risks/study notes: not wrapped in `<target>`, so failure should happen immediately.
