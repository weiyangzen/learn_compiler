# Research: sources/bpf-next/include/linux/brcmphy.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/brcmphy.h`
Purpose: Broadcom PHY/switch register/ID catalog used by PHY drivers for MDIO discovery, mode setup, LEDs, WoL, LRE/BroadR-Reach, cable diagnostics, and family-specific quirks. Important symbols are `PHY_ID_*`, Broadcom OUI masks, per-feature flags like `PHY_BRCM_*`, and large register/bitfield blocks for BCM54xx/BCM52xx/BCM7xxx families. Dependencies are `linux/phy.h` plus generic bit macros (`BIT`, `GENMASK`) from wider kernel headers; integration is as the shared hardware contract for `drivers/net/phy/*`. Risk/study notes: it is purely declarative, but wrong register family selection, shadow/expansion register confusion, or mixing legacy RDB vs expansion access paths would cause silent hardware misprogramming.
