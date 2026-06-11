# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-sme-sanity.c

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-sme-sanity.c`
Purpose: sanity exerciser for basic SME/SVE state transitions without signal handling. Important symbols: the same raw-opcode state toggles and register initializers as the sigframe testcase, plus `enable_states(state)` where states 0..4 mean FPSIMD, SVE, streaming SVE, ZA, and ZA+streaming SVE. Dependencies: Linux `getauxval` and AArch64 SVE/SME/optional SME2 support. Integration role: gives GDB simple stop points after each state transition via `dummy(); /* stop here */` so register availability/content can be checked in a controlled sequence. Risks/study notes: the file is intentionally repetitive because it wants concrete architectural side effects in many register banks.
