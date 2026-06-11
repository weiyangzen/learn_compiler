# Research: sources/binutils-gdb/sim/testsuite/bfin/se_all64bitg1opcodes.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_all64bitg1opcodes.S`
Purpose: drives a brute-force sweep of 16-bit opcode values when used as one field inside a 64-bit group-1 packet, under `# sim: --environment operating`. Key hooks are `se_all_load_insn`/`se_all_next_insn` operating on `W[P5 + 4]`, `se_all_insn_init` seeding `MNOP || NOP || NOP`, and `se_all_insn_table`, a sorted expected-`SEQSTAT` range table mostly mapping holes to `0x22` illegal-combination exceptions. Dependency/integration is entirely through `se_allopcodes.h`’s `se_all_test` harness plus `test.h`/`testutils.inc`; study risk is that table correctness and sort order are critical, because any missing or misordered range changes pass/fail semantics for the exhaustive sweep.
