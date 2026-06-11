# Research: sources/bpf-next/drivers/mfd/rk8xx-i2c.c

Source group: `group-002293-768efe520d25`
Grouped report: `Docs/researches/groups/group-002293-768efe520d25_research.md`

## `sources/bpf-next/drivers/mfd/rk8xx-i2c.c`
- Purpose: I2C transport frontend for the RK8xx family, pairing OF compatibles with variant IDs and regmap cache/volatility policies before handing control to `rk8xx_probe()`.
- Important symbols/config: per-variant `regmap_config`s and volatility callbacks (`rk801_is_volatile_reg`, `rk806_is_volatile_reg`, etc.); `struct rk8xx_i2c_platform_data` couples regmap config to a variant ID; OF match data selects the right bundle.
- Dependencies: I2C, regmap, OF matching, and exported core helpers from `rk8xx-core.c`.
- Integration role: probe gets match data, creates the regmap with the chosen configuration, and calls `rk8xx_probe()` with `client->irq`; shutdown and PM callbacks delegate to `rk8xx_shutdown()/suspend()/resume()`.
- Risks: regcache policy differs materially by variant, including `REGCACHE_NONE` for RK817/RK809, so a bad compatible can create subtle stale-register or performance issues; no non-OF fallback is visible here.
- Study notes: the main value of this file is the regmap modeling, especially which register ranges are treated as volatile for RTC, charger, gas-gauge, interrupt, and enable/status registers.
