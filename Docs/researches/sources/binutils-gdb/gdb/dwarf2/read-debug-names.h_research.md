# Research: sources/binutils-gdb/gdb/dwarf2/read-debug-names.h

Source group: `group-000299-2710c2f58ca8`
Grouped report: `Docs/researches/groups/group-000299-2710c2f58ca8_research.md`

## `sources/binutils-gdb/gdb/dwarf2/read-debug-names.h`
- Purpose: declarations/constants for the `.debug_names` reader.
- Important symbols/configuration: augmentation constants `dwarf5_augmentation_1/2/3`; `dwarf2_read_debug_names`.
- Dependencies: only forward-declares `dwarf2_per_objfile`; relies on `gdb_byte`, `ULONGEST`.
- Integration role: shared contract between DWARF initialization code and the `.debug_names` implementation.
- Risks: augmentation constants encode on-disk compatibility policy; changing them would affect interoperability with indices GDB writes/accepts.
- Study notes: `GDB3` differs from `GDB2` only in `DW_IDX_parent` interpretation.
