# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_ac_raise_mv.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ac_raise_mv.S`
Purpose: operating-environment sequencer test for AC-stage interaction between `RAISE` and register moves. Important visible symbols/configuration are `# sim: --environment operating`, the boot/IVT setup via `EVT`, `EVT15`, `EVT_OVERRIDE`, handlers `EHANDLE..I15HANDLE`, and the main `RAISE 2/5/6/7/8/9` sequence mixed with `P? = R?`, `R? = P?`, and one grouped push; it depends on `test.h`, `testutils.inc`, `std.inc`, `selfcheck.inc`, `gen_int.inc`, and `symtable.inc`. Integration role is end-to-end simulator validation for event delivery plus in-flight regmove state; risk/study note: return types (`RTN`, `RTI`, `RTX`) and the explicit NOP icache workaround make this very pipeline-model specific.
