# Research: sources/binutils-gdb/gas/symbols.h

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/symbols.h`
- Purpose: public symbol API for GAS internals.
- Important symbols: allocation helpers on `notes`; symbol lookup/creation functions; value/segment/flag accessors `S_*`; local-label helpers; chain manipulation; expression/frag accessors; usage/written/resolved markers.
- Dependencies: shared GAS types like `symbolS`, `segT`, `fragS`, `expressionS`, `asymbol`.
- Integration role: exposes almost every symbol-table service needed by parsers, emitters, relaxers, and object-format backends.
- Risks: API surface is large and stateful; many callers can implicitly promote local symbols into full symbols.
- Study notes: `S_*` accessors replace old macro-style access and hide dual local/full symbol representations.
