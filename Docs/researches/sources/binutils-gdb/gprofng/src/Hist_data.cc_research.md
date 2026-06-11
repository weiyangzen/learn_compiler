# Research: sources/binutils-gdb/gprofng/src/Hist_data.cc

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/Hist_data.cc`
- Purpose: core histogram container and sorting/formatting engine; also includes implementations for `DbeInstr`, `DbeLine`, `DbeEA`, `CStack_data`, and base `Histable`.
- Major responsibilities:
  - `Hist_data`: own `HistItem` rows, totals/min/max/threshold rows, metric metadata, sorting, thresholding, printing, and selection-to-object-id translation.
  - Sorting: `sort_compare_all`/`sort_compare_dlayout` handle alpha/value/aux sorts with special rules for `FileData`, `MemObj`, `IndexObject`, source/disassembly layouts, and function address tie-breaks.
  - Formatting: `print_label`, `print_row`, `get_histmetrics`, delta/ratio rendering via `TValue`.
  - Min/max/threshold computation: per-visible metric, with special handling for callsite-inclusive source/disassembly rows.
- `DbeInstr` highlights:
  - name synthesis includes function+offset, special pseudo-address handling for Java unknown frames, optional inline-chain annotation, and line suffixes.
  - `pc_cmp` defines ordering/overlap semantics for instructions.
- `DbeLine` highlights:
  - generates display names for function/line/source context;
  - `convertto()` resolves back to instruction/function/source file, including ambiguous source-line-to-function cases via `DbeView`/`PathTree`.
- `Histable` highlights: comparison-object cache invalidation keyed by `ExpGroup::phaseCompareIdx`.
- Dependencies: broad integration point across metrics, sessions, path tree, source files, memory/index/file objects, and comparison machinery.
- Risks: very large mixed-responsibility file; many type-specific branches mean adding new `Histable::Type` values requires touching sort/print/convert logic in multiple places.
