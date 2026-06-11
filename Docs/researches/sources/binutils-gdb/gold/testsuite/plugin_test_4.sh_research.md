# Research: sources/binutils-gdb/gold/testsuite/plugin_test_4.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_test_4.sh`
Purpose: archive-member variant of the plugin test. It checks that `plugin_test_4.a` is claimed, symbols are added/resolved from the archive context, and replacement `.o` files are later added; integration is to ensure plugin archive handling works. Risk/study: archive claims collapse multiple member behaviors into one filename.
