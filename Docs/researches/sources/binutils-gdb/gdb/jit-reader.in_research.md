# Research: sources/binutils-gdb/gdb/jit-reader.in

Source group: `group-000322-559fcdcbedc1`
Grouped report: `Docs/researches/groups/group-000322-559fcdcbedc1_research.md`

## `sources/binutils-gdb/gdb/jit-reader.in`
- Purpose: C ABI template header for external JIT readers/unwinders loaded by GDB; defines the plugin contract for debug-info ingestion and frame unwinding.
- Important symbols/configuration: `GDB_READER_INTERFACE_VERSION`; `GDB_DECLARE_GPL_COMPATIBLE_READER`; placeholder typedef `GDB_CORE_ADDR` via `@TARGET_PTR@`; symbol-building callbacks (`gdb_object_open`, `gdb_symtab_open`, `gdb_block_open`, `gdb_symtab_add_line_mapping`, `gdb_object_close`); unwind callbacks (`gdb_unwind_reg_get`, `gdb_unwind_reg_set`, `gdb_get_frame_id`); entry point `gdb_init_reader`.
- Dependencies: pure ABI surface meant for shared objects, with opaque `gdb_object`, `gdb_symtab`, `gdb_block`, `gdb_reader_funcs`, and callback structs carrying `priv_data`.
- Integration role: external readers parse target-resident JIT metadata into GDB symbol tables and optionally provide custom unwinding/frame-ID logic for JIT frames.
- Risks: strict ownership rules around `gdb_reg_value.free`, non-optional function pointers in `gdb_reader_funcs`, and version/license checks mean ABI mismatches will fail hard. Since addresses and register numbers are target/DWARF-facing, reader bugs can corrupt symbol or unwind state.
- Study notes: comments define the memory-management contract very explicitly; this file is the authoritative plugin ABI, not just declarations.
