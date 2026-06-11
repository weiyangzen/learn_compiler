# Research: sources/bpftrace/src/dwarf/dwunwind.h

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/dwarf/dwunwind.h`
- Purpose: declares the DWARF unwind extractor and table/mapping enums.
- Important symbols/configuration: map-name constants `DWUNWIND_*`; `DWARFError`; `TableMapping`; `TableType`; `DWARFUnwind` and its `TableFeedCallback`.
- Dependencies/integration: used by the loader to precompute and feed unwind-related BPF maps.
- Risks: API is callback-driven and stateful; caller must preserve ordering/keys expected by the implementation.
- Study notes: `add_pid()` is the public high-level entry point for process-centric unwind setup.
