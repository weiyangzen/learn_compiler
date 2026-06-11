# Research: sources/binutils-gdb/libdecnumber/decPacked.h

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/decPacked.h`
- Purpose: public header for packed-decimal conversion helpers.
- Important symbols/configuration: sets default `DECNUMDIGITS` to `DECPACKED_DefP` (32) if not already defined; publishes sign nibble constants including alternate plus/minus encodings and unsigned nibble.
- Dependencies/integration: includes `decNumber.h` and `decPackedSymbols.h`; API surface is only `decPackedFromNumber` and `decPackedToNumber`.
- Risks/study notes: because it may define `DECNUMDIGITS`, include order changes the inline size of `decNumber`; callers converting long packed fields must ensure the destination `decNumber` has enough storage for `length*2-1` digits.
