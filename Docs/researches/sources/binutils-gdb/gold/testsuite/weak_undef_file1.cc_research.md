# Research: sources/binutils-gdb/gold/testsuite/weak_undef_file1.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/weak_undef_file1.cc`
- Purpose: shared library that does not define the main weak-undefined symbol but does define `link_time_only`; also weakly references `v2` from the main program.
- Symbols/config: `is_such_symbol_ = 1`, `link_time_only = 1`, weak extern `v2`, pointer `v3 = &v2`, tests `t1/t2/t3`. Integration: link-time library in runtime-substitution test. Risk/study: designed so runtime-loaded alternate library can expose whether weak undef was left unresolved incorrectly.
