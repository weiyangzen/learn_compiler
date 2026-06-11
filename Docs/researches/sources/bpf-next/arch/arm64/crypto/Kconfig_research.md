# Research: sources/bpf-next/arch/arm64/crypto/Kconfig

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/crypto/Kconfig`
Purpose: Kconfig menu for arm64 accelerated crypto algorithms, covering AES/SM4/GHASH implementations using Crypto Extensions or NEON. It exposes module/built-in choices and dependency/select wiring into the crypto subsystem.

Important symbols/configuration: `CRYPTO_GHASH_ARM64_CE`, `CRYPTO_AES_ARM64_CE_BLK`, `CRYPTO_AES_ARM64_NEON_BLK`, `CRYPTO_AES_ARM64_BS`, `CRYPTO_SM4_ARM64_*`, `CRYPTO_AES_ARM64_CE_CCM`, and SM4 CCM/GCM entries. All depend on `KERNEL_MODE_NEON`; selects pull in the appropriate crypto APIs and library primitives like `CRYPTO_LIB_AES`, `CRYPTO_LIB_GF128MUL`, `CRYPTO_LIB_AES_CBC_MACS`, or `CRYPTO_SM4`.

Integration role: this controls what the `arch/arm64/crypto/Makefile` builds and how algorithm implementations register at runtime. Risks/study notes: the dependency graph is important: e.g. bit-sliced AES selects the NEON block implementation, and AES-CCM selects the CE block implementation. Help text also documents intended instruction-set assumptions, which should match runtime feature checks in code.
