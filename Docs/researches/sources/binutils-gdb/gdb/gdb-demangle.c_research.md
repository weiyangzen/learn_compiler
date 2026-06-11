# Research: sources/binutils-gdb/gdb/gdb-demangle.c

Source group: `group-000308-9a83e6627b30`
Grouped report: `Docs/researches/groups/group-000308-9a83e6627b30_research.md`

## `sources/binutils-gdb/gdb/gdb-demangle.c`
- Purpose: GDB-side demangling settings and `demangle` CLI command.
- Important symbols/configuration: global toggles `demangle` and `asm_demangle`; `current_demangling_style_string`; dynamically built `demangling_style_names` from `libiberty_demanglers`. `set_demangling_command` validates the selected style and updates `current_demangling_style`.
- Dependencies: GDB CLI command framework, libiberty demangler tables/current-style globals from `demangle.h`, and language-specific demangling via `language_defn::demangle_symbol`.
- Integration role: registers `set/show demangle`, `set/show asm-demangle`, `set/show demangle-style`, and `demangle [-l LANGUAGE] [--] NAME`. `is_cplus_marker` centralizes accepted internal-name marker chars.
- Risks: `set_demangling_command` assumes the enum command only offers valid styles and asserts on failure. Marker detection intentionally ignores `_` even though some targets use it. The command errors if a symbol cannot be demangled instead of returning raw text.
- Study notes: command parsing is lightweight; style auto-selection is mostly delegated to libiberty/global demangler state.
