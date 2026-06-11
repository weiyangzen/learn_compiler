# Research: sources/elfutils/src/addr2line.c

Source group: `group-004718-965653efca9d`
Grouped report: `Docs/researches/groups/group-004718-965653efca9d_research.md`

## `sources/elfutils/src/addr2line.c`
Purpose: implements elfutils `addr2line`, resolving addresses, symbols, functions, inline call chains, and source locations from DWARF/ELF data via `libdwfl`.

Important symbols/configuration:
- Global output flags: `print_addresses`, `only_basenames`, `use_comp_dir`, `show_flags`, `show_functions`, `show_symbols`, `show_symbol_sections`, `show_inlines`, `demangle`, `pretty`, `just_section`.
- `parse_opt()`: configures GNU-style and binutils-compatible CLI behavior.
- `handle_address()`: main parser/dispatcher for each address-like input; supports raw hex, `(section)+offset`, and `symbol+offset`.
- `print_dwarf_function()`: prefers DWARF scope info over plain symbol names; handles `DW_TAG_inlined_subroutine`.
- `print_addrsym()`: prints symbol and optionally section names from ELF symbol/relocation metadata.
- `adjust_to_section()`: rebases offsets relative to a named section, requiring exactly one module loaded.
- `get_addr_width()`: infers 32/64-bit formatting width from ELF class.
- `symname()`: optional GNU v3 ABI demangling behind `USE_DEMANGLE`.

Dependencies/integration:
- Uses `dwfl_standard_argp()` to share standard module-selection/process-core options with other elfutils tools.
- Relies on `libdwfl` for module/source lookup and `libdw` for CU/scope/line-table traversal.
- Pulls demangling from C++ ABI support when enabled.

Risks:
- Many flows assume `Dwfl_Module *mod` exists; malformed or unmatched addresses could stress null-handling paths.
- `get_addr_width()` caches width statically, so mixed 32/64-bit module scenarios in one process may print later addresses with the first-seen width.
- Symbol parsing accepts multiple syntaxes; ambiguous user input may resolve differently than expected.
- Inline reporting depends on DWARF completeness and may degrade to `??:0`.

Study notes:
- Good example of elfutils’ “DWARF first, ELF fallback” design.
- Inline expansion printing is split: initial symbol/function line in `print_dwarf_function()`, then call-site chain emission later in `handle_address()`.
- `debugpred.h` inclusion indicates optional branch-prediction instrumentation at build time.
