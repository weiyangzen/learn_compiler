# Research: sources/binutils-gdb/sim/common/cgen-defs.h

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/cgen-defs.h`
- Purpose: core CGEN simulator type/ABI glue shared before machine-generated headers are available.
- Important symbols/config: forward declarations for `ARGBUF`, `SCACHE`, `PAREXEC`, `IDESC`; semantic types `SEM_ARG`, `SEM_PC`, `SEM_BRANCH_TYPE`; computed-goto portability macros `SWITCH/CASE/BREAK`; virtual-insn declarations.
- Dependencies/integration: bridges generic simulator headers, target typedefs like `IADDR`, and later generated decode/semantic code.
- Risks: many macros encode engine strategy decisions at compile time; misuse can silently break generated code assumptions.
- Study notes: if CGEN-generated sources are hard to read, this file explains the shared vocabulary.
