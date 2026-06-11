# Research: sources/binutils-gdb/gdb/symfile-debug.c

Source group: `group-000359-152791521c5f`
Grouped report: `Docs/researches/groups/group-000359-152791521c5f_research.md`

## `sources/binutils-gdb/gdb/symfile-debug.c`
- Purpose: adds runtime logging wrappers around symbol-file readers and several `objfile` symbol-query methods.
- Important symbols/configuration: `debug_symfile` global toggle; `debug_sym_fns_data` stores original and wrapped `sym_fns`; registry key `symfile_debug_objfile_data_key`; `objfile_set_sym_fns` is the safe swap point for installing/removing wrappers.
- Dependencies: depends on `objfile` registries, `sym_fns`/`sym_probe_fns`, quick-function container `qf`, source/symtab helpers, build-id/debuginfod support, and CLI set/show command plumbing.
- Integration role: sits between normal objfile consumers and real symbol readers, logging calls without changing reader ownership; also implements `objfile::find_and_add_separate_symbol_file`, including build-id, debuglink, debuginfod, and extension-language retry flow.
- Risks: wrapper installation must preserve null function pointers exactly; `debug_sym_segments` is intentionally unreachable and relies on external call patterns staying true; logging is written around potentially-throwing paths, so message ordering matters for diagnostics.
- Study notes: this file is not just logging glue; it also hosts real `objfile` methods and the separate-debug-file search/add orchestration, so “debug” in the filename understates its scope.
