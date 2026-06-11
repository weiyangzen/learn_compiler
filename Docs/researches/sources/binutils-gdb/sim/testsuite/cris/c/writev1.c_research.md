# Research: sources/binutils-gdb/sim/testsuite/cris/c/writev1.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/writev1.c`
Straightforward `writev` smoke test: writes five iovecs to fd 1 and expects total byte count `15` plus `"pass"`. Important symbol is macro `X(x)` for static iovec construction.
