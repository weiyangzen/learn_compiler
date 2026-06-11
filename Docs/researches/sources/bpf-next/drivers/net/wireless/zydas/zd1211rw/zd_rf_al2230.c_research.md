# Research: sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_rf_al2230.c

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_rf_al2230.c`
- Purpose: AL2230/AL2230S RF backend with separate init/channel/radio-on sequences for ZD1211 and ZD1211B silicon.
- Important symbols: `IS_AL2230S()`, `zd1211_al2230_table`, `zd1211b_al2230_table`, `zd1211*_al2230_init_hw()`, `zd1211*_al2230_set_channel()`, `zd1211b_al2230_finalize_rf()`, `zd_rf_init_al2230()`.
- Dependencies/integration: relies on chip EEPROM flags `al2230s_bit` and `new_phy_layout`, uses generic RF write helpers and generic 6M patch hookup.
- Risks: heavy use of undocumented magic register/RF values; B and non-B paths differ materially; finalization toggles `CR203`/`CR240` and optionally `CR9`, so ordering matters.
- Study notes: AL2230S gets extra init writes and different RF values for band-edge behavior; this backend enables both generic 6M band patching and EEPROM-driven CCK gain patching.
