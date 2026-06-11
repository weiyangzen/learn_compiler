# Research: sources/binutils-gdb/gdbsupport/filtered-iterator.h

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/filtered-iterator.h`
Template forward iterator adaptor that skips elements rejected by a default-constructed `FilterFunc`. Important behavior: constructor advances to first accepted element, end is assumed to be default-constructible, and filter state is stored by value; risk is that this only works for iterator/filter types meeting those assumptions.
