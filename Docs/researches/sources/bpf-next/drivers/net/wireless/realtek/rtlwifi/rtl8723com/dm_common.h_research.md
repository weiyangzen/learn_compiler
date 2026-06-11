# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/dm_common.h

Source group: `group-002875-bf5a8cbc4e45`
Grouped report: `Docs/researches/groups/group-002875-bf5a8cbc4e45_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/dm_common.h`
- Purpose: prototypes for the shared DM init helpers.
- Important symbols/config: declarations for dynamic TX power, EDCA turbo, and BB power-saving init routines.
- Dependencies/integration: included by chip-local DM/HW init code.
- Risks/study notes: thin header; its main value is marking which DM setup is intentionally shared across 8723 variants.
