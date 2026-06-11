# Research: sources/binutils-gdb/sim/testsuite/bfin/se_undefinedinstruction3.S

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_undefinedinstruction3.S`
Supervisor-mode Blackfin operating-environment test for undefined 32-bit instruction fetches: `BOOT` installs event vectors, `BEGIN` emits a very large raw `.dw` opcode corpus, and `CHECKREG(r5, 2871)` asserts how many exceptions were seen. It depends on `test.h`, `testutils.inc`, and the included interrupt/MMR symbol fragments; `XHANDLE` only treats `EXCAUSE` `0x21` and `0x22` as expected and advances `RETX += 4`, so stale comments (`16 bit UI`) and the intentionally destructive/lean handler are the main study and maintenance risks.
