# Research: sources/bpf-next/drivers/crypto/amcc/crypto4xx_trng.c

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/amcc/crypto4xx_trng.c`
Purpose: optional `hwrng` frontend for the PPC4xx true RNG block, distinct from the CryptoAPI RNG in `core.c`. Important symbols: `ppc4xx_trng_data_present()` polls the TRNG busy bit, `ppc4xx_trng_data_read()` returns one 32-bit word, `ppc4xx_trng_enable()` toggles `PPC4XX_TRNG_EN` in the main device control register, and `ppc4xx_trng_probe()` locates a separate DT node, maps it, configures DALM, and registers the `hwrng`. Dependencies/integration: requires a compatible RNG DT node and `CONFIG_HW_RANDOM_PPC4XX`; uses the main crypto device only for enable/disable control bits. Risks/study notes: it manages its own MMIO mapping and registration lifetime outside the main platform device resources, so probe/remove symmetry is important to audit.
