# Research: sources/bpf-next/lib/packing.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/packing.c`
Purpose: generic bitfield pack/unpack library translating between CPU-native integers/struct fields and arbitrary packed buffer layouts.
Important symbols: `calculate_box_addr()` maps logical byte position to physical offset under `QUIRK_LSW32_IS_FIRST`, `QUIRK_LITTLE_ENDIAN`, and `QUIRK_MSB_ON_THE_RIGHT`; core engines are `__pack()`/`pack()` and `__unpack()`/`unpack()`; deprecated wrapper `packing()` dispatches by `enum packing_op`; `pack_fields_u8/u16` and `unpack_fields_u8/u16` batch field definitions using `PACKED_FIELD` metadata.
Dependencies: bitops, `GENMASK`, `bitrev8`, `linux/packing.h` field descriptors/macros.
Integration role: reusable tooling for protocols/register blocks with non-native bit ordering or sparse packed structs.
Risks: callers must ensure non-overlapping fields for the field-array helpers; `pack()` truncation is only warned in `__pack()` if `uval` exceeds field width; pointer arithmetic on `void *` is GNU C style and kernel-accepted but worth noticing.
Study notes: understand the library in “logical buffer” terms first, then map quirks; the most subtle piece is projecting a byte slice between packed bit positions and the unpacked `u64`.
