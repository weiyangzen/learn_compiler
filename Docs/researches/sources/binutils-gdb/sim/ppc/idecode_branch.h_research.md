# Research: sources/binutils-gdb/sim/ppc/idecode_branch.h

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/idecode_branch.h`
- Purpose: macro helpers for generated branch instruction semantics.
- Important symbols: `UPDATE_LK` writes `LR` with `cia + 4` when `update_LK`; `BRANCH(ADDRESS)` computes `nia` as absolute or relative using `update_AA`, masking through `IEA_MASKED`.
- Dependencies: assumes generated semantic context with `processor`, `cia`, `nia`, `LR`, `update_LK`, `update_AA`, and trace macros.
- Integration role: included into generated instruction semantics to keep branch pseudocode compact and uniform.
- Risks/study notes: pure macro interface means hidden variable dependencies are large; semantics differ with 32/64-bit mode via `ppc_is_64bit(processor)`.
