# Research: sources/bpf-next/lib/crypto/tests/sha512_kunit.c

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/tests/sha512_kunit.c`
- Purpose: SHA-512/HMAC-SHA512 KUnit wrapper around the shared hash template.
- Important symbols/config: macro block selects SHA-512/HMAC entry points and context types; `hash_test_cases[]` contains template cases plus `benchmark_hash`.
- Dependencies: `<crypto/sha2.h>`, `sha512-testvecs.h`, `hash-test-template.h`.
- Integration role: registers suite `"sha512"` and reuses common suite init/exit.
- Risks/study notes: like SHA-384, no algorithm-specific tests are added in this TU; any optimized-path edge cases would need coverage elsewhere.
