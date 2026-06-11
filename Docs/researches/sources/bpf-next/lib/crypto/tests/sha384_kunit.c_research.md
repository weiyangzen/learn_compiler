# Research: sources/bpf-next/lib/crypto/tests/sha384_kunit.c

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/tests/sha384_kunit.c`
- Purpose: minimal SHA-384/HMAC-SHA384 KUnit harness built entirely around the shared hash template.
- Important symbols/config: macro definitions bind SHA-384 and HMAC-SHA384 operations into `HASH_KUNIT_CASES`; only adds `benchmark_hash` beyond the template cases.
- Dependencies: `<crypto/sha2.h>`, `sha384-testvecs.h`, and `hash-test-template.h`.
- Integration role: registers a `kunit_suite` named `"sha384"` with shared init/exit hooks from the template.
- Risks/study notes: unlike SHA-256, there are no visible SHA-384-specific functional edge-case tests here; confidence is mostly inherited from the template and the implementation under test.
