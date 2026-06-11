# Research: sources/binutils-gdb/sim/testsuite/bfin/c_mode_user_superivsor.S

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_mode_user_superivsor.S`
User-mode interrupt/exception interaction test with handlers that mutate `I0..I3` and `M0..M3`. The main body raises many events, then checks the cumulative index/modifier register changes, so the focus is architectural state visibility across user/supervisor transitions rather than scalar `R` register results. Main risk is the file name typo (`superivsor`) and heavy dependence on exact handler side effects.
