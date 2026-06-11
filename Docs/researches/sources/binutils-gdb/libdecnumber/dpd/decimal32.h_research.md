# Research: sources/binutils-gdb/libdecnumber/dpd/decimal32.h

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/dpd/decimal32.h`
- Purpose: public header for DPD `decimal32`.
- Important symbols/configuration: defines 4-byte `decimal32`, format limits (`Pmax=7`, `Emax=96`, `Bias=101`), and compile-time `DECNUMDIGITS>=7` requirement when preset.
- Dependencies/integration: includes `decNumber.h` and `decimal32Symbols.h`; exposes string conversion, decNumber conversion, and canonicalization APIs.
- Risks/study notes: output string size constant is `15`, while implementation comments mention callers should provide at least 24 chars for formatting routines.
