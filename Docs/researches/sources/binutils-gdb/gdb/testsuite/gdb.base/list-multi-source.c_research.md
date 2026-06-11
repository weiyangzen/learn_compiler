# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/list-multi-source.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/list-multi-source.c`
Single template source used to generate multiple logical files through macros `MAIN`, `FILE_A`, `FILE_B`, and later replacement of `value_to_return`. Important function is shared static `get_value_common()` with the marked list line; integration role is testing `list` across several source instances derived from one template. Risk is that semantics depend on the external copy/replace step described in comments.
