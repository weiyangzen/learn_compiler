# Research: sources/binutils-gdb/gdb/go-lang.c

Source group: `group-000313-29b37ce39dc0`
Grouped report: `Docs/researches/groups/group-000313-29b37ce39dc0_research.md`

## `sources/binutils-gdb/gdb/go-lang.c`
- Purpose: provides core Go language support in GDB: symbol naming/demangling, package extraction, Go builtin type registration, and basic Go type classification.
- Important symbols: `go_main_name` identifies Go entrypoint by minimal symbol; `gccgo_string_p`, `sixg_string_p`, `go_classify_struct_type` detect printable Go strings; `unpack_mangled_go_symbol` parses gccgo mangled names including the newer `"go_0"` v3 form; `go_language::demangle_symbol`, `go_symbol_package_name`, `go_block_package_name` expose package-aware symbol handling; `build_go_types` and `builtin_go_type` cache per-arch Go primitive types.
- Dependencies: relies on `language_defn`, `symbol`/`block` traversal, `lookup_minimal_symbol`, GDB `registry<gdbarch>`, and C/GDB type builders like `init_integer_type`, `init_float_type`, `init_complex_type`.
- Integration role: supplies the backend used by the `go_language` class declared in `go-lang.h`, especially for mangled-name sniffing and builtin type population used by printing/parsing code elsewhere.
- Risks: mangling support is explicitly incomplete and gccgo-centric; comments note unsupported `6g` mangling and ambiguity with already-demangled or foreign-language symbols. Package parsing is heuristic and deliberately rejects many forms to avoid false positives.
- Study notes: the most reusable logic is `unpack_mangled_go_symbol`, which centralizes symbol interpretation. String classification is structural rather than name-based for gccgo, which matters when debug info omits stable typedef names.
