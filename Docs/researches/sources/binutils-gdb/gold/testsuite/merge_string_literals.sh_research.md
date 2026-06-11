# Research: sources/binutils-gdb/gold/testsuite/merge_string_literals.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/merge_string_literals.sh`
Purpose: checks cross-object string literal merging. `check()` counts occurrences of `abcd` in `merge_string_literals.stdout` and expects exactly `2`; integration is based on inspecting emitted binary/string dump output after linking two C++ objects. Risk/study: the heuristic is indirect and assumes the dump format exposes merged substrings predictably.
