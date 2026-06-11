# Research: sources/binutils-gdb/include/oasys.h

Source group: `group-000483-4cc5ad98f8fb`
Grouped report: `Docs/researches/groups/group-000483-4cc5ad98f8fb_research.md`

## `sources/binutils-gdb/include/oasys.h`
- Purpose: declares BFD-visible structures and record constants for the Oasys object/archive format.
- Important symbols/config: archive/module table structs in both host and external-byte forms, `oasys_record_enum_type`, record headers, typed record structs for data/header/symbol/section/end, relocation bit definitions, and the catch-all `oasys_record_union_type`.
- Dependencies/integration: relies on BFD types like `bfd_byte` and `file_ptr`; clearly intended for Oasys backend readers/writers that decode fixed record sizes up to 256 bytes.
- Risks: many fields are fixed-width char or byte arrays and likely format-endian specific; record sizing is implicit in struct layout and comments, so padding assumptions matter.
- Study notes: treat this as a legacy file-format schema. The archive/module metadata and the per-record union are the core pieces to understand first.
