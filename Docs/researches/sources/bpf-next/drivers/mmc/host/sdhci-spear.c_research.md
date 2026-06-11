# Research: sources/bpf-next/drivers/mmc/host/sdhci-spear.c

Source group: `group-002324-d38125077c6b`
Grouped report: `Docs/researches/groups/group-002324-d38125077c6b_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-spear.c`
- Purpose: small ST SPEAr platform SDHCI driver with minimal customization beyond clock handling and optional GPIO-based card detect.
- Important symbols/configuration: `struct spear_sdhci` stores one clock; local `sdhci_pltfm_ops` just reuses generic SDHCI callbacks; probe fixes clock to 50 MHz, requests optional CD GPIO via `mmc_gpiod_request_cd()`, and marks ADMA broken.
- Dependencies/integration: direct use of `sdhci_alloc_host()`/`sdhci_add_host()` without the `sdhci-pltfm` helper; OF match is `"st,spear300-sdhci"`; simple sleep PM disables/enables the clock around core suspend/resume.
- Risks/study notes: intentionally very thin wrapper, so most behavior is inherited from core SDHCI; the driver name is generic `"sdhci"`, which may matter when reading logs or platform-driver registration tables.
