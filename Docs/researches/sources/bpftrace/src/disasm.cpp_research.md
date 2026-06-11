# Research: sources/bpftrace/src/disasm.cpp

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/disasm.cpp`
- Purpose: runtime selection wrapper for instruction-alignment checking/disassembly support.
- Important symbols/configuration: `DummyDisasm`, `Disasm::Disasm`, compile-time `HAVE_BFD_DISASM`.
- Dependencies/integration: wraps either `BfdDisasm` or a no-support stub implementing `IDisasm`.
- Risks: behavior silently degrades to `NotSupp` when BFD disassembly is unavailable.
- Study notes: this file only handles backend selection, not disassembly logic itself.
