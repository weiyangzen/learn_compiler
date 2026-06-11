# Research: sources/bpf-next/arch/arm/crypto/Kconfig

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/crypto/Kconfig`
Purpose: Kconfig menu for accelerated ARM crypto implementations.

Important symbols/configuration: `CRYPTO_GHASH_ARM_CE`, `CRYPTO_AES_ARM_BS`, `CRYPTO_AES_ARM_CE`; all depend on `KERNEL_MODE_NEON`; they select appropriate CryptoAPI classes and helper libraries (`CRYPTO_LIB_AES`, `CRYPTO_LIB_GF128MUL`, etc.).

Dependencies/integration: Controls compilation of assembly/glue modules in `arch/arm/crypto/Makefile`.

Risks/study notes: Help text documents capability and fallback behavior; bit-sliced AES explicitly notes some operations still use fallback table-based code.
