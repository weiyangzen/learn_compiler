# Research: sources/elfutils/libdw/cfi.h

Source group: `group-004709-a20ba873e667`
Grouped report: `Docs/researches/groups/group-004709-a20ba873e667_research.md`

## `sources/elfutils/libdw/cfi.h`
- Purpose: internal interface and data model for libdw CFI parsing/execution.
- Important symbols: `struct dwarf_cie`, `struct dwarf_fde`, `struct Dwarf_CFI_s`, `enum dwarf_frame_rule`, `struct dwarf_frame_register`, `struct Dwarf_Frame_s`, and prototypes for cache/CIE/FDE/frame helpers.
- Dependencies: `libdwP.h`, `libelfP.h`, ELF `EI_*` constants, search trees and locking macros, `memory-access.h` via `BYTE_ORDER_DUMMY`.
- Integration role: shared contract between CFI readers, cache management, and frame query APIs.
- Risks: many fields are tightly coupled to parser assumptions; bitfield packing in `dwarf_frame_register` can be layout-sensitive; `default_same_value` and fake backend states are semantic policy knobs.
- Study notes: `cfa_offset` rules are encoded as a synthetic `DW_OP_bregx` in `cfa_data.offset`, which simplifies later CFA consumers.
