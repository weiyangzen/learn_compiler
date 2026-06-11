# Research: sources/bpf-next/drivers/mmc/core/pwrseq_sd8787.c

Source group: `group-002314-d81c95cdf183`
Grouped report: `Docs/researches/groups/group-002314-d81c95cdf183_research.md`

## `sources/bpf-next/drivers/mmc/core/pwrseq_sd8787.c`
- Purpose: power-sequence provider for Marvell SD8787 and Microchip WILC1000-style devices with distinct GPIO sequencing.
- Important symbols/configuration: `struct mmc_pwrseq_sd8787` holds `reset_gpio` and `pwrdn_gpio`; `mmc_pwrseq_sd8787_pre_power_on()/power_off()` implement the SD8787 sequence; `mmc_pwrseq_wilc1000_pre_power_on()/power_off()` implement an alternate sequence selected through OF match `.data`; compatibles are `"mmc-pwrseq-sd8787"` and `"mmc-pwrseq-wilc1000"`.
- Dependencies: pwrseq registry, GPIO consumer API, OF match data, platform driver core.
- Integration role: board/device-specific glue for SDIO-attached combo chips that need more than a generic reset pulse.
- Risks: fixed sleeps (`300ms`, `5ms`) are hard-coded; semantics of GPIO names change for WILC1000 (`powerdown` used as `CHIP_EN`), so bindings must match expectations exactly.
- Study notes: match data selects ops, so one driver serves two sequencing variants.
