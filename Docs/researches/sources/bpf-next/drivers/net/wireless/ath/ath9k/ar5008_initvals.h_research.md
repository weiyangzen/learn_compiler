# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar5008_initvals.h

Source group: `group-002752-0e13ad6937cf`
Grouped report: `Docs/researches/groups/group-002752-0e13ad6937cf_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar5008_initvals.h`
- Purpose: static register initialization tables for AR5008/AR5416-class hardware. These arrays are firmware-like hardware programming data embedded in the driver.
- Important symbols: `ar5416Modes`, `ar5416Common`, `ar5416BB_RfGain`, `ar5416Bank6TPC`, and `ar5416Addac`. They encode address/value sequences, often with per-band or per-channel-width variants.
- ABI/binary-tooling role: this is effectively hardware bring-up data, not logic. Consumers elsewhere will iterate these tables to program PHY/MAC/BB registers during reset/init, so exact values and ordering matter.
- Dependencies/integration: depends on chipset-specific init code elsewhere to select the correct column (5G/2G, HT20/HT40, etc.) and write values to MMIO registers.
- Risks: opaque magic numbers dominate; any change is high-risk without vendor documentation or hardware validation. Duplicated addresses with different sequential values indicate scripted analog/addac programming where write order is significant.
- Study notes: treat this file as data, not algorithmic code. Useful questions are which init path selects each table and how band/mode columns map to runtime channel configuration.
