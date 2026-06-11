# Research: sources/elfutils/libdw/dwarf_frame_info.c

Source group: `group-004709-a20ba873e667`
Grouped report: `Docs/researches/groups/group-004709-a20ba873e667_research.md`

## `sources/elfutils/libdw/dwarf_frame_info.c`
- Purpose: returns frame coverage range and signal-frame marker, while using the return value as the return-address register number.
- Important symbols: `dwarf_frame_info`.
- Dependencies: `cfi.h` and `fde->cie` internals.
- Integration role: compact metadata query for already-computed frame states.
- Risks: mixed return-channel design is easy to misuse: `-1` signals error, nonnegative return is a register number, while `start/end/signalp` are out-params.
- Study notes: `signalp` comes from CIE augmentation parsing (`'S'`) cached in `struct dwarf_cie`.
