# Research: sources/bpftrace/tests/testprogs/uprobe_test_cxx.cpp

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/testprogs/uprobe_test_cxx.cpp`
Purpose: C++-specific uprobe fixture. Important symbols: struct `Foo` with reference member, class `Bar`, `uprobeFunction1(int&, Foo&, Bar&)`, and `uprobeArray(int (&)[10])`. Integration role: validates C++ references, class layout, and array-reference arguments.
