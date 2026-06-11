# Research: sources/binutils-gdb/libdecnumber/decSingle.h

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/decSingle.h`
- Purpose: public ABI for 32-bit `decSingle`.
- Important symbols/configuration: defines `decSingle` as a 4-byte union with byte/short/word access; format constants include `Pmax=7`, exponent bias `101`, and two declets.
- Dependencies/integration: includes `decContext.h`, `decQuad.h`, and `decDouble.h`; wider-format conversions use `decDouble`; decNumber conversion macros delegate to `decimal32*`.
- Risks/study notes: no arithmetic routines are declared; like `decQuad.h`, decNumber conversion macros introduce a soft dependency on `decimal32` symbols/types being available elsewhere.
