# Research: sources/binutils-gdb/gold/cref.cc

Source group: `group-000431-4553018970ce`
Grouped report: `Docs/researches/groups/group-000431-4553018970ce_research.md`

## `sources/binutils-gdb/gold/cref.cc`
- Purpose: implements cross-reference and symbol-count reporting for link inputs.
- Important symbols:
  - `Cref_inputs`: internal collector for input objects and archive-member objects.
  - `print_symbol_counts(...)`: emits machine-readable `symbols ...` / `archive ...` lines.
  - `gather_cref(...)` and `print_cref(...)`: build and print a symbol-to-object reference table.
  - `Cref_table_compare`: sorts symbols by name, then version, then forwarder status.
  - `Cref`: thin public facade used by the rest of gold.
- Dependencies: `object.h`, `archive.h`, `symtab.h`, `cref.h`, standard containers/stdio, and global `parameters`.
- Integration role: receives object/archive events as the linker processes inputs, then produces reports for `--cref` and `--print-symbol-counts`.
- Risks:
  - `Archive_info.objects` is heap-allocated and never freed here; cleanup likely relies on process lifetime.
  - Archive map key uses `archive->name()` while stored printable name uses `archive->filename()`, so identity vs display name differ.
  - `gather_cref` inserts defining object first and all other references after; output ordering reflects collection order, not deduplicated semantics.
  - Dynamic-only references are suppressed in `print_cref`, so output is intentionally incomplete for fully dynamic symbols.
- Study notes: the reporting format is simple and stable; useful entry points are `Cref::add_object`, `add_archive_start/stop`, and the two print methods.
