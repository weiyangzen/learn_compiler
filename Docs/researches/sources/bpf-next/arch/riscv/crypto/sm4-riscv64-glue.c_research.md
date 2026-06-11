# Research: sources/bpf-next/arch/riscv/crypto/sm4-riscv64-glue.c

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/crypto/sm4-riscv64-glue.c`
Purpose: Linux crypto API glue for RISC-V accelerated SM4 single-block cipher.

Important symbols/configuration: `riscv64_sm4_setkey()` uses vector path when `crypto_simd_usable()`, else generic `sm4_expandkey`; encrypt/decrypt similarly choose vector or scalar fallback; registers one `crypto_alg` named `sm4`.

Dependencies/integration: depends on vector/SIMD helpers, generic SM4 code, and assembly entry points `sm4_expandkey_zvksed_zvkb` / `sm4_crypt_zvksed_zvkb`.

Risks: unlike AES skcipher modes, this is `CRYPTO_ALG_TYPE_CIPHER`, so single-block fallback behavior matters more. Runtime gating requires `ZVKSED`, `ZVKB`, and `vlen >= 128`.

Study notes: simpler than AES glue; main interest is its graceful fallback strategy.
