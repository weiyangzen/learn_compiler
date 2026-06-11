# Research: sources/bpf-next/drivers/crypto/amcc/Makefile

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/amcc/Makefile`
Purpose: build control for the AMCC PPC4xx crypto driver. Important configuration: `crypto4xx.o` is composed from `crypto4xx_core.o` and `crypto4xx_alg.o`, with `crypto4xx_trng.o` added when `CONFIG_HW_RANDOM_PPC4XX` is enabled. Integration/study notes: unlike the Allwinner/Amlogic drivers, RNG support is split between a CryptoAPI PRNG inside `core.c` and an optional hw_random frontend in `crypto4xx_trng.c`.
