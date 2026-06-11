# Research: sources/bpf-next/drivers/char/hw_random/npcm-rng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/npcm-rng.c`
Platform hwrng driver for Nuvoton NPCM RNG blocks, using runtime PM to power the device around reads and DT match data to select the clock-setting bits written into `NPCM_RNGCS_REG`. The core path is `npcm_rng_read()`, which polls `NPCM_RNG_DATA_VALID`, reads one byte at a time from `NPCM_RNGD_REG`, and returns `-EIO` only for blocking reads that produced nothing; init/cleanup simply set or clear `NPCM_RNG_ENABLE` while preserving the matched clock config. Risks/study notes: `pm_runtime_get_sync()` return value is ignored in the read path, and the driver mixes `devm_hwrng_register()` with an explicit unregister in remove, so lifetime handling is worth reviewing.
