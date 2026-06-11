# Research: sources/binutils-gdb/libdecnumber/decSingleSymbols.h

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/decSingleSymbols.h`
- Purpose: libgcc namespace remapping for `decSingle`.
- Important symbols/configuration: remaps conversion and utility APIs such as `decSingleFromBCD`, `decSingleToString`, `decSingleZero`.
- Dependencies/integration: included by `decSingle.h`.
- Risks/study notes: only covers the non-arithmetic surface because `decSingle` exports no arithmetic here.
