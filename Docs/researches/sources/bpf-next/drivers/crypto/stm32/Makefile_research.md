# Research: sources/bpf-next/drivers/crypto/stm32/Makefile

Source group: `group-001250-891f27de24df`
Grouped report: `Docs/researches/groups/group-001250-891f27de24df_research.md`

## `sources/bpf-next/drivers/crypto/stm32/Makefile`
- Purpose: object selection for STM32 crypto drivers.
- `CONFIG_CRYPTO_DEV_STM32_HASH` builds `stm32-hash.o`; `CONFIG_CRYPTO_DEV_STM32_CRYP` builds `stm32-cryp.o`.
- Integration role: minimal but important linkage point from Kconfig symbols into the kernel build.
