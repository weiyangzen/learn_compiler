# Research: sources/binutils-gdb/gdb/jit.c

Source group: `group-000322-559fcdcbedc1`
Grouped report: `Docs/researches/groups/group-000322-559fcdcbedc1_research.md`

## `sources/binutils-gdb/gdb/jit.c`
- Purpose: implements GDB’s JIT interface support: discovery of JIT descriptors/breakpoints, loading JIT-produced symbols via plugin or BFD, lifecycle cleanup, and optional JIT-frame unwinding through a loaded reader.
- Important symbols/configuration: `jit_reader_dir`, `jit_break_name`, `jit_descriptor_name`, `jit_debug`; loader path `jit_reader_load`/`jit_reader_unload`; reader wrapper `jit_reader`; symbol-construction proxies `gdb_object`, `gdb_symtab`, `gdb_block`; unwind proxy `jit_frame_unwind`; observer hooks `jit_inferior_created_hook`, `jit_inferior_execd_hook`, `jit_inferior_exit_hook`; commands `maintenance info jit`, `jit-reader-load`, `jit-reader-unload`.
- Dependencies: touches many core subsystems: dynamic loading (`gdb_dlopen`), inferior memory reads, objfiles/symtabs/blockvectors, breakpoints, observers, BFD symbol loading fallback, frame unwinding, regcache snapshots, CLI/UI output, and current program space iteration.
- Integration role: when a JIT producer exposes `__jit_debug_register_code` and `__jit_debug_descriptor`, this module plants event breakpoints, reads `jit_descriptor`/`jit_code_entry` chains, materializes objfiles for generated code, and prepends a JIT unwinder per architecture.
- Risks: mixed plugin/BFD fallback path is complex; stale loaded reader state or inferior exit without unregistering code requires explicit cleanup. The pseudo-unwinder caches rewritten register state in a detached regcache, so reader mistakes can yield misleading stack traces rather than obvious failures.
- Study notes: `finalize_symtab` is the bridge from plugin callback data structures to real GDB blockvectors/symtabs; `jit_frame_sniffer` does more than sniffing by performing unwind work eagerly and caching results.
