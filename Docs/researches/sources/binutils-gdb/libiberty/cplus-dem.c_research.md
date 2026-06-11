# Research: sources/binutils-gdb/libiberty/cplus-dem.c

Source group: `group-000522-643f70d825b0`
Grouped report: `Docs/researches/groups/group-000522-643f70d825b0_research.md`

## `sources/binutils-gdb/libiberty/cplus-dem.c`
- **Purpose:** top-level demangling dispatcher for libiberty; selects the active demangling engine and contains the Ada/GNAT demangler implementation.
- **Important symbols:** global `current_demangling_style`, table `libiberty_demanglers`, selectors `cplus_demangle_set_style` and `cplus_demangle_name_to_style`, dispatcher `cplus_demangle`, Ada-specific `ada_demangle`.
- **Dependencies:** depends on `demangle.h` style flags/macros, `safe-ctype.h` character predicates, libiberty allocation helpers, and external demanglers (`rust_demangle`, `cplus_demangle_v3`, `java_demangle_v3`, `dlang_demangle`).
- **Integration role:** common entrypoint used by consumers that do not want to choose a specific language ABI demangler. It also prioritizes Rust before GNU V3 because legacy Rust symbols can overlap the C++ pattern space.
- **Risks:** `current_demangling_style` is mutable global state, so behavior is process-global rather than thread-local. `cplus_demangle` mixes auto-detection and forced-style logic, which can be surprising. `ada_demangle` is handwritten string logic with many special cases and fallback-to-`<name>` behavior.
- **Study notes:** the dispatcher is simple; most file-specific complexity is in `ada_demangle`, which parses GNAT naming conventions by pattern matching rather than building an AST.
