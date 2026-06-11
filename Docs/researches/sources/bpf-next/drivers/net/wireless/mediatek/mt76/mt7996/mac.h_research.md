# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/mac.h

Source group: `group-002843-613ac156e904`
Grouped report: `Docs/researches/groups/group-002843-613ac156e904_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/mac.h`
- Purpose: small MAC-specific header extending shared `mt76_connac3_mac` definitions with DFS radar-pattern structures.
- Important symbols/configuration:
  - `struct mt7996_dfs_pulse`: software-friendly radar pulse limits such as width, power, and PRI ranges.
  - `struct mt7996_dfs_pattern`: packed layout for programmed DFS pattern parameters; fields look hardware/firmware-facing and size-sensitive.
- Dependencies:
  - Includes `../mt76_connac3_mac.h`, so it layers mt7996-specific DFS structures on top of common Connac3 MAC definitions.
- Integration role:
  - Serves as a compact ABI-style definition point for DFS pattern data shared with the rest of the driver.
  - `__packed` on `mt7996_dfs_pattern` indicates layout stability matters for register/firmware exchange.
- Risks:
  - The header contains only layout, so the main risk is silent breakage from field reordering/type changes; `__packed` reduces padding ambiguity but raises alignment sensitivity.
- Study notes:
  - Treat `mt7996_dfs_pattern` as a binary contract object, not a normal in-memory convenience struct.
  - The lack of helpers here means the actual usage/programming logic is elsewhere; this file is mainly for shape/reference.
