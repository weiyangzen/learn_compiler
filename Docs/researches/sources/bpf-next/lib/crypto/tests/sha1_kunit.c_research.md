# Research: sources/bpf-next/lib/crypto/tests/sha1_kunit.c

Source group: `group-003965-48a4877fc571`
Grouped report: `Docs/researches/groups/group-003965-48a4877fc571_research.md`

## `sources/bpf-next/lib/crypto/tests/sha1_kunit.c`
- Purpose: instantiate the generic hash/HMAC template for SHA-1.
- Important symbols/config: `HASH_*` bindings for SHA-1, `HMAC_*` bindings for HMAC-SHA1, `hash_test_suite`.
- Dependencies: `<crypto/sha1.h>`, SHA-1 vector header, template header.
- Integration role: thin per-algorithm glue; all test behavior is shared.
- Risks: no SHA-1-specific negative or legacy-quirk tests beyond template coverage.
- Study notes: structurally identical to `md5_kunit.c`; differences are almost entirely in algorithm API/macros and digest size.
