# Research: sources/bpf-next/include/linux/pata_arasan_cf_data.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/pata_arasan_cf_data.h`
Purpose: platform data definition for the Arasan CompactFlash host controller. Important symbols are `struct arasan_cf_pdata`, CF interface clock selectors (`CF_IF_CLK_*`), quirk flags (`CF_BROKEN_*`), and `set_arasan_cf_pdata()`. Dependency is `platform_device.h`; integration role is legacy board/platform configuration passed via `dev.platform_data`. Risks/study notes: this is old-style platform data rather than DT/firmware properties, and quirks represent controller incapabilities that drivers must honor.
