# Research: sources/bpf-next/lib/crypto/tests/sha224_kunit.c

Source group: `group-003965-48a4877fc571`
Grouped report: `Docs/researches/groups/group-003965-48a4877fc571_research.md`

## `sources/bpf-next/lib/crypto/tests/sha224_kunit.c`
- Purpose: SHA-224/HMAC-SHA224 KUnit suite via the shared template.
- Important symbols/config: `HASH_*` and `HMAC_*` bindings for SHA-224, `hash_test_cases`, `hash_test_suite`.
- Dependencies: `<crypto/sha2.h>`, SHA-224 vectors header, template header.
- Integration role: another minimal adapter that reuses the same generic overrun/overlap/IRQ/HMAC/benchmark machinery.
- Risks: correctness and coverage are dominated by template behavior; any SHA-224-specific implementation quirk would need a custom test not present here.
- Study notes: this file shows the intended SHA-2 integration style in the test tree: header-provided API symbols plus macro wiring, no custom suite logic.
