# Research: sources/binutils-gdb/gold/testsuite/justsyms_2.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/justsyms_2.cc`
Purpose: supplier object for the `--just-symbols` test. It defines `justsyms_string` in custom section `.gold_test`; integration is that a linker script later relocates this object, and the consumer imports only its symbol addresses. Study note: no executable logic here.
