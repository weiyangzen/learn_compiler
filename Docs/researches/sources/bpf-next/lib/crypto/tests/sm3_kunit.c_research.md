# Research: sources/bpf-next/lib/crypto/tests/sm3_kunit.c

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/tests/sm3_kunit.c`
- Purpose: SM3 KUnit harness using the shared hash template.
- Important symbols/config: `HASH`, `HASH_CTX`, `HASH_INIT/UPDATE/FINAL`; no HMAC macro block.
- Dependencies: `<crypto/sm3.h>`, `sm3-testvecs.h`, `hash-test-template.h`.
- Integration role: provides suite `"sm3"` with template tests plus `benchmark_hash`.
- Risks/study notes: copyright year is `2026`, unlike the nearby 2025 files. Visible coverage is template-only.
