# Research: sources/binutils-gdb/sim/testsuite/aarch64/testutils.inc

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/testutils.inc`
Purpose: Defines the AArch64 test harness macros used by the assembly tests. Key items: `exit`, `swiwrite`, `pass`, `fail`, and `start`; the macros synthesize service requests and invoke `hlt #0xf000`, and `start` emits `_start` plus `"pass\n"`/`"fail\n"` data. Integration role: common ABI between tests and the simulator’s semihosting/trap interface. Risks/study notes: this file is simulator-contract critical; changes here affect every AArch64 test’s control flow and output convention.
