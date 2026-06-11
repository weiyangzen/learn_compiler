# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_drv_debug.c

Source group: `group-002761-b5a0196ee9af`
Grouped report: `Docs/researches/groups/group-002761-b5a0196ee9af_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_drv_debug.c`
- Purpose: ath9k_htc debugfs and ethtool statistics surface.
- Important symbols: debugfs readers for target interrupt/TX/RX stats, host TX/RX accounting (`read_file_xmit`, `read_file_skb_rx`, `read_file_slot`, `read_file_queue`), debug-mask read/write, ethtool string/stat tables, `ath9k_htc_init_debug`, `ath9k_htc_deinit_debug`.
- Dependencies: `htc.h`, debugfs, simple_read helpers, WMI command macros, ath common spectral/debug helpers.
- Integration role: exposes both firmware-reported counters and host-side queue/SKB accounting collected via macros in `htc.h`.
- Risks: the `WMI_CMD(...)` sites rely on macro side effects into local `ret`/response storage, which is non-obvious from this file alone; this code is therefore macro-contract sensitive.
- Study notes: ethtool stats are a compact subset, while debugfs exposes richer transport and PHY error counters.
