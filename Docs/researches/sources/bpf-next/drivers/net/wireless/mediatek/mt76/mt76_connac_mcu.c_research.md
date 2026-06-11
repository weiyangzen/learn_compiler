# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac_mcu.c

Source group: `group-002836-76d6c08fa83e`
Grouped report: `Docs/researches/groups/group-002836-76d6c08fa83e_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac_mcu.c`
- Purpose: shared ConnAC/ConnAC2/ConnAC3 MCU helper implementation for MediaTek `mt76` drivers. It builds firmware commands, TLVs, scan requests, BSS/STA/WTBL updates, suspend/WoWLAN offload messages, register access, power tables, and firmware/patch download flows.
- Important symbols: `mt76_connac_mcu_*` request builders and senders; `mt76_connac_get_phy_mode[_v2|_ext]`; STA/WTBL TLV builders such as `mt76_connac_mcu_sta_tlv`, `mt76_connac_mcu_wtbl_ht_tlv`; firmware loaders `mt76_connac2_load_ram` / `mt76_connac2_load_patch`; transport header builder `mt76_connac2_mcu_fill_message`.
- Dependencies: Linux firmware API, `sk_buff`, mac80211/cfg80211 station/channel structures, transport helpers like `mt76_mcu_send_msg`, `mt76_mcu_skb_send_msg`, `__mt76_mcu_send_firmware`, WED hooks, and many SoC predicates (`is_connac2`, `is_mt7925`, `is_mt799x`, etc.) from included headers.
- Integration role: this is the protocol glue between higher-level wireless state and firmware ABI. Device-specific drivers reuse these exported helpers instead of duplicating TLV formats and command IDs.
- Risks: heavy reliance on packed struct layouts and exact endian conversion; many model-specific branches choose different command IDs or behaviors; scan and power-limit builders contain hardcoded channel lists and magic constants; error handling is mostly per-message and assumes firmware ABI stays stable.
- Study notes: the file is best read in clusters: firmware bootstrap/download, BSS/STA/WTBL TLV assembly, scan/offload/WoWLAN flows, tx-power table construction, then low-level command framing. Watch for “v1 vs connac2+” split points because semantics often change there.
