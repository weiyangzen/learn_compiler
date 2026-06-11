# Research: sources/binutils-gdb/binutils/rddbg.c

Source group: `group-000161-3787209624bc`
Grouped report: `Docs/researches/groups/group-000161-3787209624bc_research.md`

## `sources/binutils-gdb/binutils/rddbg.c`
- Purpose: Front-end loader for generic debug information. It initializes a debug handle, tries to ingest stabs from sections or symbol tables, and falls back to COFF debug parsing when appropriate.
- Important symbols/configuration: `read_debugging_info()` is the public entrypoint. `read_section_stabs_debugging_info()` scans well-known stab/stabstr section-name pairs, loads contents, and streams entries into the stab parser. `read_symbol_stabs_debugging_info()` handles a.out-style symbol-table stabs. The saved-stab ring (`saved_stabs[]`) is diagnostic context for parse failures.
- Dependencies: Uses `debug_init`, `debug_set_filename`, stab parser hooks (`start_stab`, `parse_stab`, `finish_stab`), and `parse_coff()` from `rdcoff.c`. It is BFD-driven for section lookup, raw section loading, symbol info, and stab-name rendering.
- Integration role: This is the main importer used before rendering via `prdbg.c`. It centralizes format probing: stab sections first, a.out symbol stabs second, COFF debug symbols last if no stabs were recognized.
- Risks: Section stab parsing assumes 12-byte entries and manually handles continued strings with backslash concatenation; corrupt offsets are reported but parsing continues selectively. The fallback policy marks COFF as “found” after `parse_coff()` succeeds, so mixed-format oddities depend on ordering here. Error-context retention is limited to the last 16 stab entries.
- Study notes: Start with `read_debugging_info()`. Then inspect the two stab readers to understand how Binutils normalizes disparate storage formats into the same parser callbacks, and finally note how `save_stab()`/`stab_context()` improve diagnostics for malformed debug data.
