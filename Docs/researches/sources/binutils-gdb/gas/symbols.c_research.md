# Research: sources/binutils-gdb/gas/symbols.c

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/symbols.c`
- Purpose: full GAS symbol-table implementation, including lightweight local symbols, expression resolution, cloning, local-label schemes, and symbol attribute management.
- Important symbols: `struct symbol_flags`, `struct local_symbol`, `struct symbol`, `struct xsymbol`; globals `symbol_rootP`, `symbol_lastP`, `notes`; creation paths `symbol_new`, `symbol_create`, `local_symbol_make`; resolution via `resolve_symbol_value`; definition via `colon`.
- Dependencies: BFD symbols/sections, hash tables, obstacks, expression operators, subsection state, write/reloc support, and SCFI hook `ginsn_frob_label` under `flag_synth_cfi`.
- Integration role: foundational infrastructure used across parsing, fixups, relocation generation, debug emission, and section/subsection handling.
- Risks: highly stateful code with many object-format/target hooks; local-vs-full symbol dual representation complicates invariants; recursive expression resolution must avoid loops and preserve relocation semantics; cloning/shadow symbols can be subtle.
- Study notes: important subsystems are worth reading separately: local-symbol compression, weak/weakref handling, forward-reference cloning, `$`/`fb` label encoding, and complex relocation stringification under `OBJ_COMPLEX_RELC`.
