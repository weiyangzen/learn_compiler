# Research: sources/bpf-next/drivers/s390/crypto/pkey_pckmo.c

Source group: `group-003159-267af2e9bdd0`
Grouped report: `Docs/researches/groups/group-003159-267af2e9bdd0_research.md`

## `sources/bpf-next/drivers/s390/crypto/pkey_pckmo.c`
- Purpose: CPU-instruction-backed `pkey_handler` for raw protected keys produced via the s390 `PCKMO` instruction rather than AP crypto adapters.
- Important symbols: `is_pckmo_key()` accepts clear-key and protected-key non-CCA tokens; `pckmo_clr2protkey()` maps `PKEY_KEYTYPE_*` values to `CPACF_PCKMO_*` subfunctions and emits raw protected keys plus WK VP; `pckmo_verify_protkey()` validates WK VP by comparing against a freshly generated dummy AES-128 protected key; `pckmo_key2protkey()` handles both protected-key passthrough and clear-key conversion; `pckmo_gen_protkey()` creates a random protected key by generating a dummy protected key and then randomizing only the key bytes.
- Dependencies/configuration: Uses `<asm/cpacf.h>` for `cpacf_query()`, `cpacf_test_func()`, and `cpacf_pckmo()`. Requires `S390_CPU_FEATURE_MSA`; init is guarded with `module_cpu_feature_match`. Depends on token structures and key-size helpers from `pkey_base.h` and `zcrypt_ccamisc.h`.
- Integration role: Registers `pckmo_handler` as a generic protected-key provider for subtype `PKEY_TYPE_PROTKEY`. Wrapper callbacks ignore APQN parameters because PCKMO is local CPU functionality.
- Risks: `pckmo_verify_protkey()` only cryptographically sanity-checks AES protected keys through WK VP comparison; non-AES types mainly get structural size checks. `pckmo_gen_protkey()` deliberately replaces the encrypted-key portion with random bytes after generating a valid wrapper, so correctness depends on the protected-key format tolerating that construction. Clear-key handling is blocked by `PKEY_XFLAG_NOCLEARKEY`.
- Study notes: Key type support is broader than EP11 here, including ECC, XTS, and HMAC. The protected-key token format uses `AES_WK_VP_SIZE` even for non-AES/HMAC/ECC protected blobs, which is worth tracing in `pkey_base.h`.
