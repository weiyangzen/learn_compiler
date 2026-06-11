# Research: sources/binutils-gdb/sim/testsuite/mips/fpu64-ps.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/fpu64-ps.s`
- Purpose: broad paired-single (`ps`) MIPS FPU regression covering loads/stores, pack/unpack, arithmetic, moves conditioned on GPR/FCC state, alignment operations, and basic comparisons.
- Important symbols/configuration: `check_ps` macro is the core assertion helper; test data is embedded with `.dword`; CP0 Status `FR` and `CU1` are enabled manually. Many local `writemsg` checkpoints isolate failures.
- Dependencies/integration: depends on included MIPS harness/utilities not shown (`testutils.inc`, `setup`, `writemsg`). Exercises simulator handling of FPU register layout, FCC bits, endianness-sensitive `alnv.ps`, and COP1 control transfers.
- Risks: dense file with many stateful sections; failures can come from CP0 setup, endianness handling, or FPU compare/move semantics. It only lightly tests `c.cond.ps`, as noted in comments.
- Study notes: strongest reference in this subset for MIPS paired-single semantics and for how the testsuite structures multi-step floating-point diagnostics.
