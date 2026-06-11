# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/mac.h

Source group: `group-002838-130df36fd793`
Grouped report: `Docs/researches/groups/group-002838-130df36fd793_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/mac.h`
Purpose: MAC-local constants and small packed structs shared by `mac.c` and related code.

Important symbols/configuration: TX-free and TXS bitfield definitions (`MT_TX_FREE_*`, `MT_TXS*`); DFS configuration structs `mt7915_dfs_pulse`, `mt7915_dfs_pattern`, and `mt7915_dfs_radar_spec`.

Dependencies: `mt76_connac2_mac.h` for broader descriptor definitions.

Integration role: provides the local ABI for interpreting firmware TX-free/TXS payloads and storing radar threshold tables used by DFS init.

Risks: bitfield definitions must exactly match hardware/firmware formats; `mt7915_dfs_pattern` is packed and used as an MCU-facing binary layout.

Study notes: this header is small but essential when reading `mac.c` packet completion and radar-detector setup paths.
