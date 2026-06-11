# Research: sources/bpf-next/include/linux/sizes.h

Source group: `group-003811-ff700a36cf12`
Grouped report: `Docs/researches/groups/group-003811-ff700a36cf12_research.md`

## `sources/bpf-next/include/linux/sizes.h`
- Purpose: canonical compile-time size constants from bytes through tebibyte-scale values.
- Important symbols: `SZ_*` macros from `SZ_1` up to `SZ_128T`, with 64-bit constants using `_AC(..., ULL)`.
- Dependencies/configuration: depends only on `linux/const.h` for constant typing.
- Integration role: shared by drivers and core code to avoid ad hoc hex literals and width bugs.
- Risks: names are binary-sized powers/multiples, not decimal SI units; callers must still ensure target types are wide enough for large macros.
- Study notes: this is a pure convenience/clarity header, but it is ABI-relevant when used in register/window sizing calculations.
