# Research: sources/binutils-gdb/gdb/amd64-ravenscar-thread.h

Source group: `group-000278-125ffdc19d02`
Grouped report: `Docs/researches/groups/group-000278-125ffdc19d02_research.md`

## `sources/binutils-gdb/gdb/amd64-ravenscar-thread.h`
Purpose: Declaration for AMD64 Ravenscar registration.

Important symbols/configuration:
- Exposes `register_amd64_ravenscar_ops(struct gdbarch *)`.

Dependencies/integration:
- Included by `amd64-tdep.c` to attach Ravenscar support during ABI init.

Risks:
- None beyond keeping the declaration aligned with the implementation.

Study notes:
- Pure interface header.
