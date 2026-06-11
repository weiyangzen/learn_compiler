# Research: sources/binutils-gdb/gas/ecoff.h

Source group: `group-000209-4a0ea0469bdb`
Grouped report: `Docs/researches/groups/group-000209-4a0ea0469bdb_research.md`

## `sources/binutils-gdb/gas/ecoff.h`
- Purpose: public GAS-side interface for ECOFF debugging support.
- Important symbols/configuration: almost everything is gated by `#ifdef ECOFF_DEBUGGING`; only `ecoff_generate_asm_lineno` is always declared. `ecoff_debugging_seen` is the global “any ECOFF info observed” flag.
- Dependencies: includes `coff/sym.h` and `coff/ecoff.h` for symbol/debug ABI types, and exposes hooks using GAS types like `symbolS` and `fragS`.
- Integration role: defines the object-format hook surface used by the assembler core and target backends: startup hooks, symbol hooks, directive handlers, stab ingestion, line-fixup, GP prologue update, and final debug emission via `ecoff_build_debug`.
- Risks: the API exposes many low-level entry points but not the invariants between them; callers must honor ordering such as `.file`/`.ent` state and symbol lifecycle.
- Study notes: read this as the index for `ecoff.c`; the function groups mirror the implementation structure closely.
