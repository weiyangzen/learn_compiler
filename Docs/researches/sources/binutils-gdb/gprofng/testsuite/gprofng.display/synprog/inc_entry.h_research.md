# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/inc_entry.h

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/inc_entry.h`
Header fragment representing the opening of a function body and immediately including `inc_body.h`; `endcases.c` uses it to test second-level include attribution at function entry. It depends on being placed directly after a function declarator, and its unmatched opening brace is intentional and syntax-fragile.
