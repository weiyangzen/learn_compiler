# Research: sources/bpf-next/drivers/char/hw_random/ixp4xx-rng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/ixp4xx-rng.c`
- Purpose: Minimal Intel IXP46x pseudo-RNG driver.
- Important symbols: `ixp4xx_rng_data_read()` reads one word from the mapped register; probe rejects non-IXP46x CPUs.
- Dependencies: platform MMIO, CPU detection helper `cpu_is_ixp46x()`, DT compatible `"intel,ixp46x-rng"`, hwrng core.
- Integration role: Tiny platform adapter using only the legacy `.data_read` interface.
- Risks: No readiness polling, init, or cleanup hooks; singleton static hwrng object reused across devices.
- Study notes: The file advertises pseudo-random, matching the Kconfig wording.
