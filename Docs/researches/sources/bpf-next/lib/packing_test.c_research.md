# Research: sources/bpf-next/lib/packing_test.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/packing_test.c`
Purpose: KUnit coverage for packing/unpacking across many buffer layouts and for the structured field-array helpers.
Important symbols: table-driven `cases[]` exercises all quirk combinations, multiple buffer lengths, aligned and non-aligned fields, and all-ones values; `packing_test_pack()` and `packing_test_unpack()` validate the scalar API; `test_fields[]`, `packing_test_pack_fields()`, and `packing_test_unpack_fields()` verify `pack_fields`/`unpack_fields`.
Dependencies: KUnit and `linux/packing.h`.
Integration role: regression net for the generic packing library, especially around tricky endianness/bit-order combinations.
Risks: tests are deterministic examples, not property/fuzz tests; they assume the public macros resolve correctly for the host compiler and packing header.
Study notes: the explicit expected byte arrays are good reference vectors when reasoning about quirk semantics.
