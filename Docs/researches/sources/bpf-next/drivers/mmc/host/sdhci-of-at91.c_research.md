# Research: sources/bpf-next/drivers/mmc/host/sdhci-of-at91.c

Source group: `group-002322-4b4f9dd39aef`
Grouped report: `Docs/researches/groups/group-002322-4b4f9dd39aef_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-of-at91.c`
- Purpose: Atmel/Microchip SDMMC SDHCI driver with custom clock/preset programming, force-card-detect workaround, analog calibration support, and runtime PM integration.
- Important symbols/configuration: `struct sdhci_at91_soc_data` distinguishes externally supplied vs internally generated base clock (`divider_for_baseclk` on sam9x60). `struct sdhci_at91_priv` holds three clocks and restore/calibration flags. `sdhci_at91_set_clks_presets()` rewrites capabilities and preset registers based on live clock rates using writable-capability mode through `SDMMC_CACR`.
- Dependencies: SDHCI platform layer, clock framework, runtime PM, MMC GPIO card-detect helpers, DT parsing.
- Integration role: probe acquires `baseclk`/`hclock`/`multclk`, programs capabilities and presets, parses DT, enables runtime PM, forces HS200 broken quirk, adds host, and adjusts removable-card behavior to poll or force card detect as needed. Runtime suspend/resume fully gates/ungates clocks and may restore presets after system suspend.
- Risks: `sdhci_at91_set_clks_presets()` enables clocks but does not visibly unwind on internal failures because it currently always returns 0; changes there need careful clock-balance auditing. Runtime PM assumes no controller IRQ wake when suspended, so removable-card detection relies on GPIO or polling. Forced card-detect workaround can mask true CD wiring issues.
- Study notes: this driver is unusually dependent on rewriting capability/preset registers to reflect clock topology. The custom `set_clock` intentionally avoids disabling internal clock during divisor changes due to hardware bugs.
