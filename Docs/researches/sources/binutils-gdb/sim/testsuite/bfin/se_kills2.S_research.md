# Research: sources/binutils-gdb/sim/testsuite/bfin/se_kills2.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_kills2.S`
This is a compact kill test for many RTL1-class instructions behind a not-taken conditional branch. Starting with `CC` assumed clear, each `IF !CC JUMP NEXTn` should kill the following instruction (`RAISE`, `EXCPT`, wide register pop/push, `EMUEXCPT`, raw data word, `LINK`, `UNLINK`, `LSETUP`), and the final `CHECKREG` block verifies the original `R0..R7` values survived unchanged. Dependencies are just `selfcheck.inc`, `std.inc`, `symtable.inc`; study risk is that it relies on initial `CC = 0` from reset/`ASTAT` setup rather than setting CC locally.
