# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/recursion.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/recursion.c`
Small recursion-focused reverse-step target where `foo` recurses immediately on its first source line, and `bar` wraps it. The study point is avoiding over-skipping or collapsing multiple recursive frames during reverse stepping.
