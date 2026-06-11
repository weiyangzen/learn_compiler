# Research: sources/binutils-gdb/sim/testsuite/bfin/se_regmv_usp_sysreg.S

Source group: `group-000658-0315e58c938e`
Grouped report: `Docs/researches/groups/group-000658-0315e58c938e_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_regmv_usp_sysreg.S`
Purpose: direct register-move test from `USP` to many system registers, plus a small sanity sweep of legal moves to/from `USP`. This file is much smaller than the interrupt harness-based tests and runs as a straight-line self-check.

Important symbols/configuration: each block loads a distinctive 32-bit constant into `R0`, writes `USP = R0`, moves `USP` into a target sysreg (`ASTAT`, `RETS`, `LC0`, `LT0`, `LB0`, `LC1`, `LT1`, `LB1`, `CYCLES2`, `CYCLES`, `SEQSTAT`, `SYSCFG`, `RETI`, `RETX`, `RETN`, `RETE`), then reads back into `R1`. Many targets are validated with `CHECKREG`; `CYCLES2` is deliberately written before `CYCLES`, and its readback is delayed due to a documented ordering “KLUDGE”. The closing block writes `USP` from many GPR/P-reg/accumulator sources and reads `USP` into accumulator halves to smoke-test assembler acceptance and simulator decode.

Dependencies: only `selfcheck.inc`, `std.inc`, and `symtable.inc` are included; there is no explicit EVT setup in the visible chunk. The test depends on assembler support for the USP/sysreg move encodings.

Integration role: ABI/binary-tooling relevant register-move coverage for special-register transfer instructions, especially those not commonly used in normal code generation. It is valuable for both simulator execution and assembler/disassembler round-trip confidence.

Risks: some moves are not checked, likely because the destination register semantics are not stable or readable in a useful way (`ASTAT`, `SEQSTAT`, `SYSCFG`). Cycle counter behavior is explicitly special-cased, so timing-sensitive implementations may still diverge.

Study notes: the comments around `CYCLES2`/`CYCLES` are the main clue that these encodings have nontrivial ordering behavior and should not be treated like ordinary sysreg moves.
