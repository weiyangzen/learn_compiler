# Research: sources/binutils-gdb/gdb/unittests/unpack-selftests.c

Source group: `group-000398-7405ee05b8b4`
Grouped report: `Docs/researches/groups/group-000398-7405ee05b8b4_research.md`

## `sources/binutils-gdb/gdb/unittests/unpack-selftests.c`
- Purpose: architecture-parameterized test for `unpack_field_as_long` on a synthetic struct with alignment-sensitive fields.
- Important symbols: `unpack_field_as_long_tests`, `builtin_type`, `arch_composite_type`, `append_composite_type_field`, `append_composite_type_field_aligned`.
- Dependencies: `value.h`, `gdbtypes.h`, `arch-utils.h`, `selftest-arch.h`, runtime byte order via `gdbarch_byte_order`.
- Integration role: verifies field extraction from raw struct bytes respects signedness, field layout, and target endianness.
- Risks/study notes: only two fields are modeled, but the second field is deliberately aligned to offset 4, making layout generation part of the test.
