# Research: sources/bpf-next/drivers/reset/reset-npcm.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-npcm.c`
Purpose: NPCM7xx/NPCM8xx reset controller with USB reset sequencing, optional restart support, and auxiliary clock-controller spawning for NPCM8xx.

Important symbols/configuration: `npcm_reset_xlate()` encodes `(offset << 8) | bit` but only allows offsets present in the SoC-specific `ipsrst` list; `npcm_usb_reset_*()` perform boot-time PHY/device/host sequencing keyed off GCR `MDLR` enable bits; restart uses `NPCM_SWRSTR` plus a configurable `nuvoton,sw-reset-number`.

Dependencies/integration: Platform MMIO driver plus syscon GCR lookup; SoC differences come from `of_match_table` data. For NPCM8xx it creates an auxiliary device named `clk-npcm8xx`.

Risks/study notes: `rc->info` is consumed in `npcm_usb_reset()` and later switch logic, but the visible probe never assigns it from match data before calling that function, which looks like a real integration bug in the shown subset. This file also mixes reset-controller duties with clock auxiliary-device bootstrapping.
