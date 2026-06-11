# Research: sources/binutils-gdb/gdb/type-codes.def

Source group: `group-000397-fe418bd402a1`
Grouped report: `Docs/researches/groups/group-000397-fe418bd402a1_research.md`

## `sources/binutils-gdb/gdb/type-codes.def`
Macro-driven registry of GDB type codes, meant to be included by code that defines `OP(...)`. It enumerates core ABI/language-relevant categories like pointers, arrays, structs/unions, refs, member pointers, fixed point, internal functions, namelists, etc.; integration is purely generative, and study should note the comments describing semantic/ABI assumptions such as column-major arrays and Itanium-style member-pointer representation.
