# Research: sources/binutils-gdb/libdecnumber/dpd/decimal128Local.h

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/dpd/decimal128Local.h`
- Purpose: tiny private helper header for sign manipulation on `decimal128`.
- Important symbols/configuration: `decimal128SetSign`, `decimal128ClearSign`, `decimal128FlipSign` choose the sign byte using `WORDS_BIGENDIAN`.
- Dependencies/integration: used by compiler support code, not the general decNumber API.
- Risks/study notes: macro bodies assume raw byte layout and no aliasing barriers; header guard is atypical because it checks `DECIMAL128LOCAL` but never defines it in the shown file.
