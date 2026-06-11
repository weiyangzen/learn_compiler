# Research: sources/bpf-next/drivers/crypto/stm32/Kconfig

Source group: `group-001250-891f27de24df`
Grouped report: `Docs/researches/groups/group-001250-891f27de24df_research.md`

## `sources/bpf-next/drivers/crypto/stm32/Kconfig`
- Purpose: build-time enablement for STM32 HASH and CRYP accelerators.
- `CRYPTO_DEV_STM32_HASH`: gated by `ARCH_STM32 || ARCH_U8500` and `HAS_DMA`; selects `CRYPTO_HASH`, MD5, SHA1, SHA256, SHA512, SHA3, and `CRYPTO_ENGINE`.
- `CRYPTO_DEV_STM32_CRYP`: gated by `ARCH_STM32 || ARCH_U8500`; selects `CRYPTO_HASH`, `CRYPTO_ENGINE`, and `CRYPTO_LIB_DES`.
- Integration role: these symbols directly control whether `stm32-hash.o` and `stm32-cryp.o` are linked.
- Study note: the Kconfig dependencies reflect feature split: HASH explicitly requires DMA support, while CRYP does not, because the driver has IRQ/CPU fallback paths.
