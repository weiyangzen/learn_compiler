# Research: sources/binutils-gdb/gprofng/src/Emsgnum.h

Source group: `group-000467-b6b28dd2377f`
Grouped report: `Docs/researches/groups/group-000467-b6b28dd2377f_research.md`

## `sources/binutils-gdb/gprofng/src/Emsgnum.h`
- Purpose: central numeric registry for collector errors, warnings, and comments.
- Important symbols/configuration: `COL_ERROR_*` occupy low integers starting at `0`, warnings start at `200`, comments at `400`. The names map directly to the formatting switch in `Emsg.cc`.
- Dependencies: none beyond preprocessor inclusion.
- Integration role: stable symbolic IDs for serialized or cross-module message reporting; keeps UI-facing formatting separate from producers that only emit codes/params.
- Risks: plain macros pollute the global namespace; additions require manual updates in `Emsg.cc` or messages fall into the default `"Number %d"` path.
- Study notes: the comments document intended semantics and are useful when reading old experiment formats or collector code that only stores numeric flavors.
