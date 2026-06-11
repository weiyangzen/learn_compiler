# Research: sources/bpf-next/crypto/testmgr.c

Source group: `group-000975-fdd7feb22e71`
Grouped report: `Docs/researches/groups/group-000975-fdd7feb22e71_research.md`

## `sources/bpf-next/crypto/testmgr.c`

Purpose: central Linux crypto self-test framework for registered algorithms. It dispatches per-algorithm tests from `alg_test()` across hash, shash/ahash, skcipher, AEAD, compression, DRBG, KPP, akcipher, and signature APIs, using built-in vector suites plus optional randomized “slow” fuzz-style coverage under `CONFIG_CRYPTO_SELFTESTS_FULL`.

Important symbols/configuration:
- Module params: `notests`, `noslowtests`, `fuzz_iterations` gate all testing behavior.
- Build gates:
  - `#ifndef CONFIG_CRYPTO_SELFTESTS`: `alg_test()` is a no-op.
  - `CONFIG_CRYPTO_SELFTESTS_FULL`: enables slow/randomized configs, SIMD-disable paths, fuzz loops.
- Core descriptors:
  - `struct alg_test_desc` maps algorithm name to `test()` function, optional `generic_driver`, `fips_allowed`, and typed suite union.
  - `alg_test_descs[]` is the large sorted manifest of supported algorithms and test-vector tables.
- Scatterlist/config machinery:
  - `struct test_sg_division`, `struct testvec_config`, `struct test_sglist`, `build_test_sglist()`, `build_cipher_test_sglists()`.
  - Default coverage presets: `default_cipher_testvec_configs[]`, `default_hash_testvec_configs[]`.
- Memory safety helpers:
  - poison markers via `TESTMGR_POISON_BYTE`, `testmgr_poison()`, `testmgr_is_poison()`.
  - `verify_correct_output()` and `is_test_sglist_corrupted()` detect overruns and request/sg corruption.
- Randomized generation:
  - `generate_random_testvec_config()`, `generate_random_hash_testvec()`, `generate_random_aead_testvec()`, `generate_random_cipher_testvec()`.
  - `build_generic_driver_name()` derives fallback `*-generic` names for comparison testing.

Dependencies:
- Heavy use of Linux crypto subsystem frontends: `<crypto/aead.h>`, `hash.h`, `skcipher.h`, `rng.h`, `drbg.h`, `akcipher.h`, `kpp.h`, `acompress.h`, `sig.h`.
- Depends on kernel memory, scatterlist, async wait/callback, randomness, FIPS, and SIMD-test internals (`crypto/internal/simd.h`, `fips_enabled`, `fips_fail_notify()`).
- Test vector definitions/macros are external via `"testmgr.h"`; this file orchestrates but does not define the vector payloads.

Integration role:
- Exported entrypoint `EXPORT_SYMBOL_GPL(alg_test)` is the public hook used when algorithms register or are validated.
- `alg_test()` resolves tests by both algorithm name and driver name, with special handling for `CRYPTO_ALG_TYPE_CIPHER` and `CRYPTO_ALG_TYPE_LSKCIPHER` by wrapping names as `ecb(...)`.
- In FIPS mode, failures escalate to `fips_fail_notify()` and `panic()`, while unsupported/non-approved algorithms return `-ECANCELED` through `alg_fips_disabled()`.
- One-time init via `DO_ONCE(testmgr_onetime_init)` validates descriptor ordering and test-config sanity before use.

Risks / sharp edges:
- `alg_test_descs[]` must remain sorted; correctness of `alg_find_test()` depends on it.
- `valid_testvec_config()` encodes nontrivial invariants: digest mode cannot combine with flush/nosimd split behavior; nosimd cannot coexist with `CRYPTO_TFM_REQ_MAY_SLEEP`.
- Randomized tests rely on `prandom`, intentionally non-cryptographic; they are for structural stress, not entropy validation.
- Generic-implementation comparison assumes naming conventions or correct `generic_driver`; bad mappings silently reduce coverage or skip comparison on `-ENOENT`.
- AEAD negative tests allow algorithm-specific ambiguity via `einval_allowed` and AAD-embedded IV behavior via `aad_iv`; callers extending suites must understand these exceptions.
- In FIPS mode, a test failure is fatal, so descriptor mistakes or flaky randomized behavior would be high impact.

Study notes:
- Good entry path: `alg_test()` -> `alg_find_test()` -> type-specific `alg_test_*()`.
- For buffer-layout testing, focus on `build_test_sglist()` and `testvec_config`; that is where alignment, page crossing, in-place vs out-of-place, and flush/import-export state transitions are modeled.
- Hash testing is especially thorough: both shash and ahash paths are exercised when possible, with export/import state validation.
- AEAD/skcipher testing validates not just outputs but request structure immutability and scatterlist integrity, which is important for kernel ABI/driver correctness.
- The file mixes legacy/simple block-cipher tests (`crypto_cipher`) with modern async request-based APIs; both remain supported in the registry.
