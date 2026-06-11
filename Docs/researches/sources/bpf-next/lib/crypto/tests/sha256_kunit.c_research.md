# Research: sources/bpf-next/lib/crypto/tests/sha256_kunit.c

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/tests/sha256_kunit.c`
- Purpose: wires SHA-256 and HMAC-SHA256 into the shared KUnit hash test template, then adds SHA-256-specific tests and a benchmark for `sha256_finup_2x()`.
- Important symbols/config: macro block defines `HASH_*` and `HMAC_*` names before including `hash-test-template.h`; extra tests are `test_sha256_finup_2x`, `test_sha256_finup_2x_defaultctx`, `test_sha256_finup_2x_hugelen`, and `benchmark_sha256_finup_2x`.
- Dependencies: `<crypto/sha2.h>`, local `sha256-testvecs.h`, KUnit helpers, VM allocation helpers, and template-provided utilities such as `test_buf`, `rand_bytes`, `rand_length`, `hash_suite_init`, `benchmark_hash`.
- Integration role: validates normal digest/HMAC behavior via the template, then specifically checks the optimized dual-finup API against scalar `update/final`, including guarded-buffer OOB detection and large `bytecount` handling.
- Risks/study notes: `alloc_guarded_buf()` only uses `vmalloc()` plus end-of-allocation placement; the comment says “followed by an unmapped page”, but this implementation does not explicitly reserve a guard page in the visible code. `test_sha256_finup_2x()` also asserts the input ctx is not modified, so callers must expect `sha256_finup_2x()` to be logically const over the supplied initial state.
