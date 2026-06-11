# Research: sources/binutils-gdb/sim/testsuite/bfin/se_allopcodes.h

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_allopcodes.h`
This is the reusable opcode-sweep harness: `reset_dags` normalizes DAG/pointer state to `0x02000000`, `LOAD_PFX` selects 16- vs 32-bit table element width, and `se_all_test` installs `_evx` as EVT3, enables single-step (`SYSCFG = 1`), runs `_usr`, then classifies exceptions by matching the current opcode against a caller-supplied sorted range table. Important symbols are `_location`, `_table`, `_next_location`, `_last_excause`, `se_all_load_table`, and extension hooks `se_all_new_insn_stub`/`_log`; dependencies are the caller macros documented at the top plus `test.h`/`testutils.inc`. Main risks are hidden harness contracts: table must terminate with zero, be sorted, and “legal” opcodes must raise only single-step (`EXCAUSE 0x10`), otherwise the framework reports failure.
