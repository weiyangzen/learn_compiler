# Research: sources/bpf-next/drivers/mmc/core/pwrseq_emmc.c

Source group: `group-002314-d81c95cdf183`
Grouped report: `Docs/researches/groups/group-002314-d81c95cdf183_research.md`

## `sources/bpf-next/drivers/mmc/core/pwrseq_emmc.c`
- Purpose: simple eMMC hardware reset power-sequence provider.
- Important symbols/configuration: `struct mmc_pwrseq_emmc` wraps a `reset_gpio` and restart notifier; `mmc_pwrseq_emmc_reset()` toggles reset with `1us` assert and `200us` recovery; `mmc_pwrseq_emmc_reset_nb()` repeats that path during restart; DT match is `"mmc-pwrseq-emmc"`.
- Dependencies: generic pwrseq registry, GPIO consumer API, platform driver core, restart notifier API.
- Integration role: provides `reset()` for hosts/cards that need dedicated eMMC reset signalling, including emergency reboot coverage when GPIO access is atomic-safe.
- Risks: emergency reboot support is disabled for sleepy GPIO controllers; reset timing is fixed in code; provider only exposes reset, not power-on/power-off sequencing.
- Study notes: probe path is short; the key design choice is conditional registration of a high-priority restart handler.
