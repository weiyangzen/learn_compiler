# Research: sources/binutils-gdb/gdb/go-lang.h

Source group: `group-000313-29b37ce39dc0`
Grouped report: `Docs/researches/groups/group-000313-29b37ce39dc0_research.md`

## `sources/binutils-gdb/gdb/go-lang.h`
- Purpose: declares the Go language integration surface for GDB and the per-architecture builtin Go type bundle.
- Important symbols: `struct builtin_go_type` enumerates all primitive Go types cached per architecture; `enum go_type` currently distinguishes only `GO_TYPE_STRING`; exported helpers `go_main_name`, `go_classify_struct_type`, `go_symbol_package_name`, `go_block_package_name`, `builtin_go_type`; class `go_language` overrides `language_defn` hooks for demangling, type printing, value printing, parsing, string-type detection, and symbol-name storage policy.
- Dependencies: includes `language.h`, `gdbtypes.h`, `symtab.h`, and `value.h`; the class depends on other translation units to define `print_type`, `value_print_inner`, and `parser`.
- Integration role: this is the public contract between generic GDB language infrastructure and the Go-specific implementation spread across `go-lang.c`, `go-typeprint.c`, and `go-valprint.c`.
- Risks: interface exposes only a narrow `go_type` taxonomy, so higher-level Go semantics are limited unless extended elsewhere. `parser` is declared but not visible here, so this subset does not show expression parsing behavior.
- Study notes: `store_sym_names_in_linkage_form_p()` returning `true` is an important design choice; it means GDB keeps Go linkage names and demangles on demand rather than normalizing symbols up front.
