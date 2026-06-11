# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/branch2.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/branch2.s`
PA 2.0 branch supplement centered on `bb` using `%sar`/control registers and the branch-stack instructions `clrbts/popbts/pushnom/pushbts`. `.LEVEL 2.0` and `%cr11`/`%sar` syntax are the important dependencies; this integrates as coverage for PA2-specific control-flow forms, with small scope but good value for specialized parser paths.
