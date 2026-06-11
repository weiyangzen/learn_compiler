# Research: sources/bpf-next/include/linux/packing.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/packing.h`
- Bitfield packing/unpacking framework for structured binary layouts.
- Important symbols/config: `packed_field_u8/u16`, `PACKED_FIELD()`, quirks flags (`QUIRK_MSB_ON_THE_RIGHT`, `QUIRK_LITTLE_ENDIAN`, `QUIRK_LSW32_IS_FIRST`), primitive `pack()/unpack()/packing()`, and structured `pack_fields_*` / `unpack_fields_*`. Large generated `CHECK_PACKED_FIELDS_*` macros enforce compile-time ordering/overlap/size rules.
- Dependencies/integration: combines bitops, array-size/build-bug machinery, and `_Generic` dispatch to validate static field tables before runtime packing.
- Risks/study notes: field descriptors require descending bit ranges (`startbit >= endbit`) and 1/2/4/8-byte unpacked storage sizes only. The generated checker only supports arrays up to 50 fields unless regenerated, which is an explicit maintenance constraint.
