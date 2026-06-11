# Research: sources/bpf-next/lib/crypto/tests/ghash_kunit.c

Source group: `group-003965-48a4877fc571`
Grouped report: `Docs/researches/groups/group-003965-48a4877fc571_research.md`

## `sources/bpf-next/lib/crypto/tests/ghash_kunit.c`
- Purpose: GHASH KUnit suite built on the reusable hash test template, plus GHASH-specific key-preparation and alignment/IRQ tests.
- Important symbols: `test_key`, `ghash_init_withtestkey()`, `ghash_withtestkey()`, `HASH_*` macro bindings, `test_ghash_allones_key_and_message()`, `check_key_consistency()`, guarded/minimal-alignment tests, IRQ test state and callback, `ghash_suite_init()/exit()`.
- Dependencies: `<crypto/gf128hash.h>`, generated vectors header, `hash-test-template.h`, `kunit_run_irq_test()`.
- Integration role: adapts GHASH’s keyed API into the template’s unkeyed-hash shape, then adds low-level ABI-sensitive checks around `ghash_preparekey()`.
- Risks: `KUNIT_ASSERT_MEMEQ(test, key1, key2, sizeof(*key1))` bakes in bytewise equality of prepared-key structs, so architecture-specific hidden padding or alternate internal encodings would break tests even if hashing stayed correct.
- Study notes: this suite is testing more than math correctness; it is checking no overreads, 8-byte alignment sufficiency, and identical key preparation when vector/FPU state is unavailable.
