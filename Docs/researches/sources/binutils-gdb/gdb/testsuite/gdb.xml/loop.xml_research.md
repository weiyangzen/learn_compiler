# Research: sources/binutils-gdb/gdb/testsuite/gdb.xml/loop.xml

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/loop.xml`
Purpose: recursive-include error case. Important symbols/config: `<xi:include href="loop.xml"/>`. Dependencies/role: ensures the XML loader detects include cycles. Risks/study notes: self-reference is explicit and should not be expanded indefinitely.
