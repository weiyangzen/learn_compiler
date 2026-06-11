# Research: sources/binutils-gdb/libdecnumber/dpd/decimal32.c

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/dpd/decimal32.c`
- Purpose: DPD decimal32 conversion/stringification implementation.
- Important symbols/configuration: `decimal32FromNumber` handles rounding, overflow/underflow, and clamp/fold-down; `decimal32ToNumber` decodes 32-bit payload via combination field plus up to three declets; `decimal32ToString` manually formats coefficient and exponent.
- Dependencies/integration: depends on `decNumber` core plus shared DPD helpers/tables from `decimal64.c`; contains a `DECDPUN==3 && pad==0` fast path when packing.
- Risks/study notes: NaN payload preservation is limited by format precision; string conversion uses fixed-size `BIN2CHAR` table copies for speed; canonicalization is round-trip based, not bit-pattern-rule based.
