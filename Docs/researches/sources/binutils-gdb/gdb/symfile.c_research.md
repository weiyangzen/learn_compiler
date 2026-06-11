# Research: sources/binutils-gdb/gdb/symfile.c

Source group: `group-000359-152791521c5f`
Grouped report: `Docs/researches/groups/group-000359-152791521c5f_research.md`

## `sources/binutils-gdb/gdb/symfile.c`
- Purpose: main symbol-file management implementation for GDB: opening BFDs, reading symbols, relocating sections, loading separate debuginfo, CLI commands, overlay support, and symbol reloads.
- Important symbols/configuration: global registries and knobs include `symtab_fns`, `readnow_symbol_files`, `readnever_symbol_files`, `print_symbol_loading`, `auto_solib_add`, `overlay_debugging`, `overlay_cache_invalid`, `debug_file_directory`, `separate_debug_file_debug`; major entry points include `symbol_file_add*`, `symbol_file_command`, `add_symbol_file_command`, `remove_symbol_file_command`, `generic_load`, `reread_symbols`, `clear_symtab_users`.
- Dependencies: very broad; BFD, objfiles, breakpoints, inferiors/targets, solib handling, path utilities, CLI option/completion systems, observers, language system, selftests, and overlay-aware `gdbarch` hooks.
- Integration role: central coordinator between file format readers (`sym_fns`), program-space objfile lifetime, breakpoint/varobj/source cache invalidation, shared library loading, and user-facing commands.
- Risks: many global side effects and stateful flows; symbol reload path manually reconstructs objfile state and depends on call order; section relocation logic handles tricky cases like relocatable files, prelink section renaming, PIE offset deferral, and overlay/LMA vs VMA mapping; separate debug lookup mixes filesystem, CRC, sysroot, symlink, and debuginfod behaviors.
- Study notes: useful internal seams are `syms_from_objfile_1` for initial read, `default_symfile_offsets` for relocation policy, `addr_info_make_relative` for section matching, `symbol_file_add_with_addrs` for lifecycle/confirmation logic, and the overlay block near the end for legacy runtime-mapped-section support.
