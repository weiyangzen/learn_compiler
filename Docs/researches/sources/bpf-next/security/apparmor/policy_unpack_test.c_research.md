# Research: sources/bpf-next/security/apparmor/policy_unpack_test.c

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/apparmor/policy_unpack_test.c`
Purpose: KUnit coverage for the exported AppArmor unpacking primitives, especially bounds checks and pointer rollback semantics.

Important symbols/configuration:
- `MODULE_IMPORT_NS("EXPORTED_FOR_KUNIT_TESTING")` pulls in the visibility-exported helpers.
- `build_aa_ext_struct()` constructs an in-memory packed stream with `AA_NAME`, `AA_STRING`, `AA_U32`, `AA_U64`, `AA_BLOB`, and `AA_ARRAY` records.
- Tests cover `aa_inbounds`, `aa_unpack_array`, `aa_unpack_blob`, `aa_unpack_str`, `aa_unpack_strdup`, `aa_unpack_nameX`, `aa_unpack_u16_chunk`, `aa_unpack_u32`, `aa_unpack_u64`, `aa_unpack_X`.

Dependencies:
- Depends on `policy_unpack.h` exports marked via `VISIBLE_IF_KUNIT`/`EXPORT_SYMBOL_IF_KUNIT`.
- Uses unaligned helpers and KUnit allocators/assertions.

Integration role:
- Verifies the parser building blocks used by `policy_unpack.c`, especially that failure paths restore `e->pos` and that name/code matching behaves as expected.

Risks:
- Fixture layout is hand-encoded via offsets/macros; if format tags or lengths change, tests can become brittle.
- Some tests intentionally move `e->end` beyond allocated memory and rely on address comparison only; those are safe only because the test never dereferences past the buffer.

Study notes:
- Good entry point for understanding the packed wire format’s micro-structure.
- The tests emphasize the contract that failed unpacks must not advance the stream cursor.
