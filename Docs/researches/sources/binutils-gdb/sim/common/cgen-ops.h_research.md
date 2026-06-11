# Research: sources/binutils-gdb/sim/common/cgen-ops.h

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/cgen-ops.h`
- Purpose: semantic arithmetic/bit-manipulation helper macros and inline functions for generated interpreters.
- Important symbols/config: mode-specific ops like `ADDSI`, `SRLDI`, `ROLQI`; sign/zero extension macros; subword/join helpers; overflow/carry helpers `ADDCFSI`, `SUBOFDI`; fatal hook `cgen_rtx_error`.
- Dependencies/integration: used heavily by CGEN semantic code to keep generated instruction bodies portable and compact.
- Risks: many operations rely on C integer semantics and compile-time type sizes; DI paths split between macro and function implementations depending on `DI_FN_SUPPORT`.
- Study notes: when reading generated semantics, treat this file as the instruction-algebra standard library.
