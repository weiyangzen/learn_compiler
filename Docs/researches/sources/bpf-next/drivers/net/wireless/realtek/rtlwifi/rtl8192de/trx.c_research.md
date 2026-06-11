# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/trx.c

Source group: `group-002868-703b851e64a7`
Grouped report: `Docs/researches/groups/group-002868-703b851e64a7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/trx.c`
- Purpose: TX descriptor construction and queue kick logic for 8192DE PCI transmit paths.
- Important symbols/config: `_rtl92de_map_hwqueue_to_fwqueue`, early-mode header insertion, `rtl92de_tx_fill_desc`, `rtl92de_tx_fill_cmddesc`, descriptor ownership check, and `rtl92de_tx_polling`.
- Dependencies: relies on descriptor bitfield setters/macros from shared code, DMA mapping APIs, MAC/PHY state in `rtl_priv`, and descriptor layout from `trx.h`.
- Integration role: this is the data-plane serializer that translates mac80211 TX metadata into the hardware TX descriptor ABI.
- Risks: many conditionals on band/rate/bandwidth/QoS/AMPDU/security; DMA mapping errors simply return without obvious caller recovery here; early-mode modifies skb headroom and requires exact descriptor offsets.
- Study notes: `rtl92de_tx_fill_desc` is the best place to understand hardware queue selection, rate forcing, encryption flags, and 40 MHz subcarrier encoding.
