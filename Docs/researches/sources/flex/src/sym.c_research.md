# Research: sources/flex/src/sym.c

## Purpose
This file implements the symbol tables used by flex for name definitions, start conditions, and character-class text reuse. It provides installation, lookup, and growth logic for symbols referenced while parsing scanner specifications.

## Important APIs/Data Structures
- Hash table machinery:
  - `struct hash_entry`
  - `typedef struct hash_entry **hash_table`
  - `hashfunct`
  - `addsym`
  - `findsym`
- Public symbol-table APIs:
  - `ndinstal`
  - `ndlookup`
  - `scinstal`
  - `sclookup`
  - `scextend`
  - `cclinstal`
  - `ccllookup`
- Global tables:
  - `ndtbl`
  - `sctbl`
  - `ccltab`

## Control Flow
1. Parser and scanner actions call `ndinstal()` to register `%name` definitions and `ndlookup()` to expand `{name}` references.
2. `scinstal()` assigns a new start-condition index, ensures backing arrays are large enough via `scextend()`, records its name, and creates epsilon start/BOL NFA states.
3. `sclookup()` resolves `<STATE>` references in rules.
4. `cclinstal()` and `ccllookup()` provide a text-to-number cache for character classes.
5. All insertions funnel through `addsym()`, which prevents duplicates and chains entries by hash bucket.

## Dependencies
- Includes `flexdef.h`.
- Allocates NFA start-condition states via `mkstate()` from `nfa.c`.
- Uses diagnostic helpers such as `synerr()`, `format_pinpoint_message()`, and `flexfatal()`.

## Integration Points
- `parse.y` and `scan.l` are the major clients for all three symbol domains.
- Start-condition installation directly mutates automaton setup arrays consumed later by the NFA/DFA pipeline.
- Name-definition lookup affects regex tokenization because definitions are expanded back into the scanner input stream.

## Risks
- `ccllookup()` dereferences the result of `findsym()` directly; it assumes unknown entries map to the static empty-entry object with zero `int_val`.
- The hash tables have fixed bucket counts, so very large definition sets rely on chaining rather than resizing.
- `scinstal()` links naming, indexing, and NFA state creation in one step, so partial failure would leave global state inconsistent.

## Test/Build Signals
- Start-condition, named-definition, and character-class tests all depend on this file.
- Duplicate-definition and undeclared-start-condition diagnostics are direct behavioral signals for these routines.
