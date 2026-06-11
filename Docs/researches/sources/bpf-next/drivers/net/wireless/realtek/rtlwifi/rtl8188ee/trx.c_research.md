# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/trx.c

Source group: `group-002864-a5fd2c254301`
Grouped report: `Docs/researches/groups/group-002864-a5fd2c254301_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/trx.c`
- Purpose: PCI TX/RX datapath glue: hardware queue mapping, RX descriptor parsing and PHY status translation, TX descriptor filling, command descriptor creation, descriptor accessor helpers, and TX polling.
- Important symbols: `_rtl88ee_query_rxphystatus`, `_rtl88ee_translate_rx_signal_stuff`, `rtl88ee_rx_query_desc`, `rtl88ee_tx_fill_desc`, `rtl88ee_tx_fill_cmddesc`, `rtl88ee_set_desc`, `rtl88ee_get_desc`, `rtl88ee_tx_polling`.
- Dependencies/integration: sits between mac80211 SKBs/`ieee80211_rx_status` and the 8188EE descriptor ABI from `trx.h`; calls into DM/antenna/PHY helpers and uses many `reg.h` constants and `rtl_priv` structures.
- Risks/study notes: RX signal computations use many empirical offsets and per-rate branches. `rtl88ee_is_tx_desc_closed()` ignores its `index` argument and inspects `ring->idx`, which is suspicious if callers expect arbitrary-slot checks. DMA addresses are written as 32-bit values via descriptor helpers, so high-address handling depends on broader PCI setup not shown here.
