# Research: sources/binutils-gdb/gdb/amd64-ravenscar-thread.c

Source group: `group-000278-125ffdc19d02`
Grouped report: `Docs/researches/groups/group-000278-125ffdc19d02_research.md`

## `sources/binutils-gdb/gdb/amd64-ravenscar-thread.c`
Purpose: AMD64 support for Ravenscar task/thread context decoding.

Important symbols/configuration:
- `register_layout[]` maps the Ravenscar `Context_Buffer` record to GDB register numbers; only callee-saved GPRs plus `RIP`, `RFLAGS`, and `RSP` are stored.
- `amd64_ravenscar_ops` instantiates `ravenscar_arch_ops` from that layout.
- `register_amd64_ravenscar_ops` installs the ops on a `gdbarch`.

Dependencies/integration:
- Uses generic Ravenscar machinery from `ravenscar-thread.h` and is called from `amd64_init_abi`.

Risks:
- The layout must exactly match the Ada runtime’s `Context_Buffer`; unsaved caller registers are intentionally unavailable.

Study notes:
- Very small but important: it defines the ABI contract between GDB and Ravenscar runtime context-switch records.
