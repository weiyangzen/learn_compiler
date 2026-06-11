# Research: sources/binutils-gdb/sim/testsuite/sh/resbank.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/resbank.s`
Purpose: covers banked register save/restore instructions `stbank`, `ldbank`, and `resbank`. Important symbols are macro `SEND` for bank/register addressing, magic `trapa #13` to set `ibnr`, and the second `resbank` test that restores from a synthetic stack frame with BO set. Integration role is deep simulator state management coverage; risk is heavy dependence on undocumented or harness-specific trap behavior.
