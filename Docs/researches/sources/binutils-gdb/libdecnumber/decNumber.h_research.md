# Research: sources/binutils-gdb/libdecnumber/decNumber.h

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/decNumber.h`
- Purpose: primary public ABI for arbitrary-precision decimal numbers in `libdecnumber`; defines `decNumber` layout, classification bits, conversion APIs, arithmetic APIs, and predicates.
- Important symbols/configuration: `DECDPUN` controls digits stored per `decNumberUnit`; `DECNUMDIGITS` controls inline capacity; `DECNUMUNITS` derives storage size; `DECNEG/DECINF/DECNAN/DECSNAN` encode sign/special states in `bits`.
- Dependencies/integration: requires `decContext.h`; includes `decNumberSymbols.h` for symbol remapping under `IN_LIBGCC2`; most APIs take `decContext *` for precision, rounding, and status propagation.
- Risks/study notes: storage is partly flexible-by-convention, not a C flexible array, so callers must overallocate when `digits > DECDPUN`; changing `DECDPUN` or `DECNUMDIGITS` without recompiling the library breaks layout assumptions; `decNumberIsZero` depends on canonical zero encoding (`digits==1`, `lsu[0]==0`, not special).
