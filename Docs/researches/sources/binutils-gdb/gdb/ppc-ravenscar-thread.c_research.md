# Research: sources/binutils-gdb/gdb/ppc-ravenscar-thread.c

Source group: `group-000337-ad0454975c37`
Grouped report: `Docs/researches/groups/group-000337-ad0454975c37_research.md`

## `sources/binutils-gdb/gdb/ppc-ravenscar-thread.c`
- Purpose: maps Ada Ravenscar runtime task-context layouts onto GDB PowerPC registers.
- Important symbols/config:
  - `powerpc_context_offsets[]`: sparse register-to-offset table for standard PPC Ravenscar contexts.
  - `e500_context_offsets[]`: alternate sparse table for e500/SPE targets, including upper GPR halves and `FSCR`.
  - `ppc_ravenscar_powerpc_ops` / `ppc_ravenscar_e500_ops`: `ravenscar_arch_ops` instances built from those tables.
  - `register_ppc_ravenscar_ops` / `register_e500_ravenscar_ops`: install the chosen ops on a `gdbarch`.
- Dependencies: `ravenscar-thread.h` framework, PPC register numbering from `ppc-tdep.h`.
- Integration role: target-specific adapter so generic Ravenscar thread support can read saved task contexts on PPC.
- Risks:
  - Layouts are entirely hardcoded offsets; no validation or versioning is visible here.
  - `NO_OFFSET` sparse entries mean incomplete register restoration is intentional and must match runtime save conventions.
- Study notes: this file is mostly data tables; understanding it requires knowing how `ravenscar_arch_ops` interprets an offset array.
