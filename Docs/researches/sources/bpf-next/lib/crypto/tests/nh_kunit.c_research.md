# Research: sources/bpf-next/lib/crypto/tests/nh_kunit.c

Source group: `group-003965-48a4877fc571`
Grouped report: `Docs/researches/groups/group-003965-48a4877fc571_research.md`

## `sources/bpf-next/lib/crypto/tests/nh_kunit.c`
- Purpose: direct NH correctness test against four canned outputs.
- Important symbols: `test_nh()`, local `key` buffer converted by `le32_to_cpu_array()`, `hash` output buffer sized by `NH_NUM_PASSES`, `nh_test_suite`.
- Dependencies: `<crypto/nh.h>`, KUnit, generated NH vectors header.
- Integration role: validates the endian-prepared key path and one-shot `nh()` behavior for specific lengths.
- Risks: no suite init, no benchmark, no buffer-overrun or alignment coverage; key conversion is performed in the test, so callers must remember NH expects CPU-endian key words rather than raw LE bytes.
- Study notes: the explicit `le32_to_cpu_array()` step is the main ABI clue here; the published test key bytes are serialized, not directly consumable without conversion.
