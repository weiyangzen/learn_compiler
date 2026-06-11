# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/jit-reader.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/jit-reader.c`
Implements a custom GDB JIT reader/unwinder plugin. Important pieces are `read_debug_info`, register helpers, `read_sp`, `unwind_frame`, `get_frame_id`, `destroy_reader`, and `gdb_init_reader`; it maps the fake `jithost_abi` into blocks/line info and unwinds the stack-mangling JIT function by demangling `%rsp`. Integration role is direct reader-API coverage, including symbol creation and custom unwinding. Risk/study note: it is explicitly AMD64-specific via DWARF register numbers and assumes the exact machine-code pattern from `jit-reader-host.c`.
