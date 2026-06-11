# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-stap-wrong-subexp.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-stap-wrong-subexp.S`
Negative parser fixture for malformed SystemTap expressions. Probes include bad subexpressions such as `-4@$-3($4+$3)` and `-4@$-3+($22/$2)-$16`, intended to trigger parser rejection paths. Depends on `<sys/sdt.h>`. Integration role is explicitly failure-oriented: it checks diagnostics/robustness, not execution behavior.
