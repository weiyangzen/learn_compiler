# Research: sources/bpftrace/src/cxxdemangler/cxxdemangler.h

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/cxxdemangler/cxxdemangler.h`
- Purpose: declares the C++ symbol demangling function.
- Important symbols/configuration: `char *cxxdemangle(const char *mangled)`.
- Dependencies/integration: caller owns the returned buffer and must `free()` it.
- Risks: ownership contract is manual and easy to misuse.
- Study notes: both backends preserve the same signature.
