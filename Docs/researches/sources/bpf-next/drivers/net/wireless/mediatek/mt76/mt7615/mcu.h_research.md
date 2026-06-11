# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mcu.h

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mcu.h`
- Purpose: defines MT7615/MT7663 MCU command and event wire formats, firmware-state enums, and small control TLVs used by the driver/firmware boundary.
- Important symbols: `struct mt7615_mcu_txd` is the legacy MCU TX descriptor; `struct mt7615_uni_txd` is the unified firmware-v3 command header with `s2d_index` and `option` bits controlling routing, ACK, and set/query semantics; `struct mt7615_mcu_rxd` is the base RX event header.
- Important payloads/config: `enum` SKU indices map per-rate power entries; `struct mt7615_mcu_rdd_report` is a large DFS/radar report layout; `struct mt7615_roc_tlv` carries remain-on-channel parameters; `FW_STATE_*` and `DBDC_TYPE_*` encode firmware readiness and dual-band feature classes.
- Dependencies/integration: includes `mt76_connac_mcu.h`; consumed by bus-specific MCU init/send paths and testmode/DFS/ROC code.
- Risks: these packed, endian-tagged structs are ABI-sensitive; any field/order mistake breaks firmware interop, especially large nested radar pulse arrays and `option` bit interpretation.
- Study notes: track which callers still use legacy `mt7615_mcu_txd` versus unified `mt7615_uni_txd`; firmware version gates in `mt7615.h` are relevant when reading command paths.
