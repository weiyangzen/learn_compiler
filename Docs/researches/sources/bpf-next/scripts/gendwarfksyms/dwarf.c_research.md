# Research: sources/bpf-next/scripts/gendwarfksyms/dwarf.c

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/gendwarfksyms/dwarf.c`
- Purpose: core DWARF walker for `gendwarfksyms`. It locates exported symbols, renders canonical type strings into DIE-fragment caches, resolves fully qualified names, and applies stable-kABI rules.
- Important areas:
  - Attribute helpers: `get_*_attr()` wrappers around libdw accessors.
  - FQN pass: `resolve_fqns()` populates `DIE_FQN` cache entries across namespaces/classes/structs.
  - Rendering: many `process_*_type()` handlers serialize DWARF tags into a normalized textual form.
  - Expansion control: `process_type()` uses per-symbol `expansion_cache` to expand struct/union/enum/class bodies only once and stores either `DIE_COMPLETE` or `DIE_UNEXPANDED`.
  - Export discovery: `process_exported_symbols()` matches requested symbol names and processes `DW_TAG_subprogram` / `DW_TAG_variable`.
- Stable-kABI logic: `get_union_kabi_status()`, `is_kabi_ignored()`, and related helpers recognize `__kabi_reserved*`, `__kabi_ignored*`, and `__kabi_renamed*` conventions to preserve versioning across layout-compatible backports.
- Dependencies/integration: tightly coupled to `symbols.c`, `die.c`, `kabi.c`, and libdw/libdwfl. `process_cu()` is the per-compilation-unit entry point used by the CLI driver.
- Risks/study notes: behavior is intentionally strict; unexpected DWARF shapes call `error()`. Formatting state (`do_linebreak`, `indentation_level`) is global, not reentrant. The stable-mode ABI logic relies on very specific struct/union patterns and naming conventions.
