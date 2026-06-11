# Research: sources/bpf-next/drivers/mmc/host/sdhci-bcm-kona.c

Source group: `group-002321-45bbcac7b859`
Grouped report: `Docs/researches/groups/group-002321-45bbcac7b859_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-bcm-kona.c`
- Purpose: Broadcom Kona-specific SDHCI platform driver with extra top-level core reset/init and software-emulated card-detect signaling.
- Important symbols/configuration: `sdhci_bcm_kona_sd_reset()` and `sdhci_bcm_kona_sd_init()` manipulate nonstandard `KONA_SDHOST_*` registers. `sdhci_bcm_kona_sd_card_emulate()` updates CORESTAT bits to synthesize insert/remove interrupts from GPIO state. Platform ops extend standard SDHCI with `card_event` and `platform_send_init_74_clocks`.
- Dependencies: SDHCI platform layer, clock framework, OF/MMC parsing, and GPIO-based card-detect/write-protect from MMC helpers.
- Integration role: Wraps an SDHCI-compatible block that still requires Broadcom top-level enable/reset and manual card-present signaling. Probe enables the core clock, resets the host, adds the host, and optionally emulates permanent-card insertion for eMMC.
- Risks: Several timing-sensitive write-after-write delays are hard-coded because the core misbehaves on back-to-back register accesses. Card-detect depends on emulation logic matching GPIO reality; if the GPIO path is wrong, the internal SDHCI logic will not see insert/remove events.
- Study notes: This file is small but hardware-specific. The emulated CD path is the key distinction from generic `sdhci-pltfm` users.
