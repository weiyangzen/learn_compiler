# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/jit-protocol.h

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/jit-protocol.h`
Re-declares the GDB JIT ABI rather than including upstream `jit.h`. Important symbols are `jit_actions_t`, `struct jit_code_entry`, `struct jit_descriptor`, global `__jit_debug_descriptor`, and noinline notifier `__jit_debug_register_code`; integration role is the ABI contract shared by all JIT tests. Study note: because this is an ABI fixture, field layout and types are the critical content.
