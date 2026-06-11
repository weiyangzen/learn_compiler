# Research: sources/bpf-next/arch/arm/crypto/aes-ce-glue.c

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/crypto/aes-ce-glue.c`
Purpose: CryptoAPI wrapper for the ARMv8 CE AES assembly implementation.

Important symbols/configuration: Key expansion via `ce_aes_expandkey()` builds encryption and equivalent-inverse decryption schedules using `ce_aes_sub()`/`ce_aes_invert()`. Exposes skcipher algorithms for `ecb(aes)`, `cbc(aes)`, `cts(cbc(aes))`, `ctr(aes)`, and `xts(aes)` with priority `300`.

Dependencies/integration: Uses NEON critical sections (`kernel_neon_begin/end`), `skcipher_walk`, `crypto/xts.h`, and module CPU feature gating `module_cpu_feature_match(AES, aes_init)`.

Risks/study notes: Tail handling for CTR, CBC-CTS, and XTS spans both C and assembly. All fast paths assume NEON availability in kernel mode and careful walk chunk sizing. XTS uses two AES contexts and validates keys with `xts_verify_key()`.
