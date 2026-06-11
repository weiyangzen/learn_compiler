# Research: sources/bpftrace/src/dwarf/dwunwind_loader.cpp

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/dwarf/dwunwind_loader.cpp`
- Purpose: bridges `DWARFUnwind` output into `BpfBytecode` maps, with a two-phase parse-then-feed workflow.
- Important symbols/configuration: `parse_dwarf_unwind()`, `feed_dwarf_unwind()`.
- Dependencies/integration: used from `BPFtrace::run()` before and after bytecode loading. Phase 1 buffers unwind tables in memory and resizes target maps; phase 2 writes arrays/hash-map contents into actual BPF maps.
- Risks: strict ordering assumptions on generated keys; resize/update failures are treated as internal bugs; map names are hardwired to the `DWUNWIND_*` constants.
- Study notes: this split exists because dynamic hash-map resizing is not assumed available at load time.
