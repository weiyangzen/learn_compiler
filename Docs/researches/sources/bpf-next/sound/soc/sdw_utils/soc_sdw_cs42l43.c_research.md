# Research: sources/bpf-next/sound/soc/sdw_utils/soc_sdw_cs42l43.c

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/sdw_utils/soc_sdw_cs42l43.c`
- Purpose: Generic helper set for CS42L43 headset, speaker, and DMIC paths, plus optional CS35L56 bridge integration.
- Key symbols: `asoc_sdw_cs42l43_hs_rtd_init()` creates the jack, maps buttons, and selects `CS42L43_SYSCLK_SDW`; `asoc_sdw_cs42l43_spk_rtd_init()` adds speaker routes and enforces `CS42L43_SPK_VOLUME_0DB`; `asoc_sdw_cs42l43_spk_init()` increments amp count and chains to the CS35L56 sidecar helper.
- Dependencies/integration: expects `asoc_sdw_mc_private` and generic card endpoints like `"Headphone"`, `"Headset Mic"`, `"Speaker"`, and `"DMIC"`; uses the bridge helper for sidecar amps.
- Risks/study notes: speaker volume limiting is policy embedded in the helper; multiple init paths append to `card->components`, so repeated usage assumes consistent lifetime/order of those strings.
