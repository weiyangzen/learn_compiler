# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/table.h

Source group: `group-002875-bf5a8cbc4e45`
Grouped report: `Docs/researches/groups/group-002875-bf5a8cbc4e45_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/table.h`
- Purpose: extern declarations for the RTL8723BE init tables defined in `table.c`.
- Important symbols/config: exported array names and lengths for PHY, page-group, radio, MAC, and AGC tables.
- Dependencies/integration: included by code that loads hardware parameter tables during init/calibration.
- Risks/study notes: trivial header, but the pairing between `*_ARRAY` and `*_ARRAYLEN` is part of the table ABI; mismatches would break parsers without compile-time detection.
