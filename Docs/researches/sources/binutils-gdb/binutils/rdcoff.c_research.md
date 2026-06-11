# Research: sources/binutils-gdb/binutils/rdcoff.c

Source group: `group-000161-3787209624bc`
Grouped report: `Docs/researches/groups/group-000161-3787209624bc_research.md`

## `sources/binutils-gdb/binutils/rdcoff.c`
- Purpose: Converts COFF debug symbols into Binutils’ generic debug IR. It parses COFF type encodings, struct/union/enum definitions, symbol classes, functions, blocks, locals, parameters, and line mappings.
- Important symbols/configuration: `struct coff_symbols` tracks both logical symbol index and raw COFF symbol-table index including aux entries. `struct coff_types` provides sparse cached slots keyed by COFF symbol index. `parse_coff_type()` recursively interprets pointer/function/array decorations and delegates to `parse_coff_base_type()`. `parse_coff()` is the main driver.
- Dependencies: Uses BFD COFF internals and symbol/aux retrieval APIs (`bfd_coff_get_syment`, `bfd_coff_get_auxent`), plus generic debug builders/recorders from `debug.h`/`budbg.h`. It also pulls `libcoff.h` for internal type-mask macros and relies on `coff_data(abfd)` masks via local macro redefinitions.
- Integration role: `rddbg.c` calls `parse_coff()` as a fallback when stabs were not found in COFF-flavoured objects. The result is a populated generic debug handle later printable by `prdbg.c`.
- Risks: This is tightly coupled to BFD internals and historic COFF layouts. Array-dimension handling mutates aux-entry dimension data in place as recursion consumes dimensions. Many type sizes are hardcoded (`int`/`long` as 4 bytes, `long double` as 12), which is format-assumption-heavy. Error handling mostly bails out on malformed aux/symbol data.
- Study notes: The main path is `parse_coff() -> parse_coff_type()/parse_coff_symbol()`. For type resolution behavior, focus on `coff_get_slot()` and the indirect-type placeholder path when a referenced tagged type has not been defined yet.
