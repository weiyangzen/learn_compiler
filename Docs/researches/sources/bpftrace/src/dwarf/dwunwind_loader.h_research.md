# Research: sources/bpftrace/src/dwarf/dwunwind_loader.h

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/dwarf/dwunwind_loader.h`
- Purpose: declares the parse/feed DWARF unwind loader helpers.
- Important symbols/configuration: function signatures for the two-phase loader.
- Dependencies/integration: thin interface between runtime orchestration and the DWARF extractor.
- Risks: none beyond the underlying loader logic.
- Study notes: both helpers operate on already-created `BpfBytecode` objects.
