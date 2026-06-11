# Research: sources/bpf-next/include/linux/mfd/bcm2835-pm.h

Source group: `group-003774-7007ae947668`
Grouped report: `Docs/researches/groups/group-003774-7007ae947668_research.md`

## `sources/bpf-next/include/linux/mfd/bcm2835-pm.h`
- Purpose: minimal shared state for the BCM2835/BCM2711/BCM2712 power-management MFD/syscon block.
- Important symbols: `enum bcm2835_soc` distinguishes supported SoCs; `struct bcm2835_pm` holds kernel device pointer plus three MMIO bases (`base`, `asb`, `rpivid_asb`) and detected SoC type.
- Dependencies/integration: includes `regmap.h` but does not use regmap in the visible struct, so either downstream users or other headers rely on that include. Consumers likely use this as shared per-device data among PM/watchdog/reset-style children.
- Risks: MMIO-only struct with multiple base pointers implies variant-specific address routing; child drivers need to know which pointer is valid on which SoC. No access helpers are provided here.
- Study notes: this header is intentionally thin; the main thing to track is that the same logical PM block spans different SoC generations.
