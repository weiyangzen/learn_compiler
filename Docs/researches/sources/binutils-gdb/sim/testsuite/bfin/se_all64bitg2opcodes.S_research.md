# Research: sources/binutils-gdb/sim/testsuite/bfin/se_all64bitg2opcodes.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_all64bitg2opcodes.S`
Purpose: same exhaustive harness as group 1, but for the second tested field in a 64-bit group-2 packet. Important differences are `se_all_load_insn`/`se_all_next_insn` targeting `W[P5 + 6]` and a different, much denser illegal range table (`0x0001..0x9bff`, several holes near `0x9cxx..0x9fxx`, then `0xa000..0xffff`), again expecting `SEQSTAT` low bits `0x22`. Integration is via `se_allopcodes.h`; study note is to compare this table against group 1 to understand packet-position sensitivity of Blackfin decode legality.
