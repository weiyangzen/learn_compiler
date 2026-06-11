# Research: sources/bpf-next/lib/crypto/tests/sha3_kunit.c

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/tests/sha3_kunit.c`
- Purpose: combines shared SHA3-256 template tests with direct one-shot SHA3/SHAKE regression tests, NIST vectors, multi-squeeze behavior tests, and guarded-buffer checks.
- Important symbols/config: only `HASH_*` macros are defined because there is no HMAC path here; hardcoded expected outputs for `sha3_224/256/384/512`, `shake128`, `shake256`; helpers `shake()` and `shake_init()` abstract algorithm choice.
- Dependencies: `<crypto/sha3.h>`, `sha3-testvecs.h`, shared template helpers (`test_buf`, seeded/random generators, benchmark), and KUnit.
- Integration role: extends beyond fixed digest checking into API semantics: repeated squeezing must equal one-shot output, variable input/output lengths up to 4096 are folded into consolidated SHA3-256 checks, and buffer-end sensitivity is probed.
- Risks/study notes: sample vectors are labeled as generated from OpenSSL and NIST examples are noted in comments, but this file embeds only final byte strings. `test_shake_with_guarded_bufs()` relies on `test_buf` tail placement rather than explicit guard-page allocation, so it is stronger for overlap/end-of-buffer behavior than for guaranteed page-fault detection.
