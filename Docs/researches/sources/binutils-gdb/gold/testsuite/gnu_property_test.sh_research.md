# Research: sources/binutils-gdb/gold/testsuite/gnu_property_test.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/gnu_property_test.sh`
Purpose: verifies merged `.note.gnu.property` output. It checks note count, ELF-class-dependent alignment, and merged semantic strings like stack size `0x111100`, `no copy on protected`, ISA used/needed, and `IBT`; integration is a textual readelf/objdump oracle for gold’s property combiner. Risk/study: relies on pretty-printer wording such as `<unknown: 10>`.
