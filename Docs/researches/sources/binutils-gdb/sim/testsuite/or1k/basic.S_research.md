# Research: sources/binutils-gdb/sim/testsuite/or1k/basic.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/basic.S`
- Purpose/config: broad OpenRISC smoke/integration test covering register arithmetic before stack setup, RAM read/write paths, arithmetic/logical/shift ops, flag-setting instructions, jumps/branches, `rfe`, `movhi`, and `cmov`. It uses `STANDARD_TEST_HEADER/BODY` separately because it needs early pre-stack checks.
- Key symbols/deps/integration/risks: depends on `or1k-asm-test-env.h`; important study points are the early `r1` destructive test, manual RAM address usage (`FIRST_RAM_ADDR`), and heavy use of delay-slot wrappers. This is high-value integration coverage, but it is dense and can conflate memory, flag, and control-flow failures.
