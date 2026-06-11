# Research: sources/binutils-gdb/sim/testsuite/h8300/orl.s

Source group: `group-000662-dbbe3d1d868d`
Grouped report: `Docs/researches/groups/group-000662-dbbe3d1d868d_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/orl.s`
This is a small register-only `or.l` test for H8/300H, H8S, and H8SX. The important split is that `or.l #xx:16, er0` is H8SX-only, while 32-bit immediate and register-source forms are shared; all cases verify the result in `er0` and preservation of non-target registers. It depends only on `testutils.inc`, and its main limitation is that CCR behavior is left as `fixme` and there is no memory or addressing-mode coverage.
