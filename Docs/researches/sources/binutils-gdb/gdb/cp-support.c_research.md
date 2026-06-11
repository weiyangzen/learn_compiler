# Research: sources/binutils-gdb/gdb/cp-support.c

Source group: `group-000293-5109097726ec`
Grouped report: `Docs/researches/groups/group-000293-5109097726ec_research.md`

## `sources/binutils-gdb/gdb/cp-support.c`
Purpose: broad C++ support utility file covering demangled-name parsing/canonicalization, typedef expansion, overload discovery, RTTI-type lookup, demangler crash containment, symbol-name matching, and maintenance/selftest commands.

Important symbols/configuration:
- Canonicalization pipeline: `cp_canonicalize_string*`, `replace_typedefs()`, `inspect_type()`, and qualified/template-specific helpers rewrite parsed demangle trees into canonical spellings.
- Name decomposition helpers: `cp_class_name_from_physname`, `method_name_from_physname`, `cp_func_name`, `cp_remove_params_if_any`, `cp_find_first_component`, `cp_entire_prefix_len`, `find_toplevel_char`.
- Overload collection: `make_symbol_overload_list`, `add_symbol_overload_list_using`, `add_symbol_overload_list_adl`, `add_symbol_overload_list_qualified`.
- RTTI utility: `cp_lookup_rtti_type`.
- Demangler wrapper: `gdb_demangle()` forces `DMGL_VERBOSE` and, under `HAVE_WORKING_FORK`, can catch demangler crashes with signal/`setjmp` machinery and deferred main-thread reporting.
- Search/matching: `cp_search_name_hash`, `cp_get_symbol_name_matcher`, `cp_symbol_name_matches_1` implement C++-specific lookup/completion semantics, including scope elision for wild matching and ABI-tag handling.
- CLI/selftest hooks: `maint cplus`, `maint cplus first_component`, `info vtbl`, maintenance toggle `catch-demangler-crashes`, and multiple selftests.

Dependencies:
- Demangler/libiberty APIs, symbol/block/type/value/expression lookup, current inferior/program-space state, main-thread scheduling, signal handling, selftest framework, and `cp-abi` for `info vtbl`.

Integration role:
- Shared utility substrate for C++ expression parsing, lookup, completion, demangling, and presentation across GDB.

Risks:
- Typedef replacement repeatedly reparses type-printer output; correctness depends on printer/parser round-tripping.
- Several algorithms intentionally accept malformed/incomplete input in completion mode, which increases branch complexity.
- Crash-catching demangler path is conditional and global (`catch_demangler_crashes`), so behavior differs by platform/build.
- Some parsing helpers assume mostly-valid demangled input and may only degrade via complaints, not strict validation.

Study notes:
- `demangle_parse_info` ownership chaining is important: parse-tree nodes can reference obstack-backed strings from merged parses.
- `cp_symbol_name_matches_1` explains GDB’s user-facing behavior where unqualified names can match deeper C++ scopes during wildcard-like lookup.
- Selftests in this file are high-value documentation for matching and param-stripping edge cases.
