# Research: sources/bpf-next/drivers/mmc/host/sdhci-npcm.c

Source group: `group-002322-4b4f9dd39aef`
Grouped report: `Docs/researches/groups/group-002322-4b4f9dd39aef_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-npcm.c`
- Purpose: minimal Nuvoton NPCM SDHCI platform driver with per-SoC quirk tables.
- Important symbols/configuration: two `sdhci_pltfm_data` variants differentiate NPCM7xx and NPCM8xx, mainly whether `SDHCI_QUIRK2_NO_1_8_V` is set. Probe uses `of_device_get_match_data()`, optional enabled clock, capability readout, DT parsing, then `sdhci_add_host()`.
- Dependencies: SDHCI platform wrapper, clock framework, OF match data, MMC DT parsing.
- Integration role: this is a thin shim that selects quirks and exposes 8-bit capability if `SDHCI_CAPABILITIES` advertises it; removal delegates to `sdhci_pltfm_remove`.
- Risks: little local logic, so most behavior depends on generic SDHCI. Probe directly returns on parse/add failures without explicit host cleanup, assuming `sdhci_pltfm_init()`/devm patterns cover it.
- Study notes: useful as a baseline example of the smallest viable platform SDHCI driver in this directory.
