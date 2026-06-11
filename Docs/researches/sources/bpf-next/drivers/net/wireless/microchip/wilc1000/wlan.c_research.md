# Research: sources/bpf-next/drivers/net/wireless/microchip/wilc1000/wlan.c

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/wlan.c`
- Purpose: transport-independent WILC core for queueing, bus wake/sleep arbitration, TX/RX framing, ISR handling, firmware download/start/stop, config packet commit, chip ID detection, and NVM MAC extraction.
- Important symbols: TX/RX queue helpers (`wilc_wlan_txq_*`, `wilc_wlan_rxq_*`), TCP ACK filter helpers, power-save bus gates `acquire_bus`/`release_bus`, interrupt path `wilc_handle_isr`, firmware path `wilc_wlan_firmware_download`, init/start/stop functions, config RPC helpers `wilc_wlan_cfg_set/get/commit`.
- Dependencies/integration: consumes the bus-specific `wilc_hif_func` from SDIO/SPI, uses layout/register constants from `wlan.h`, WID encoding from `wlan_cfg.*`, and external callbacks from `cfg80211`/netdev-facing code such as `wilc_frmw_to_host`, `wilc_wfi_mgmt_rx`, `wilc_mac_indicate`.
- Risks/study notes: many register accesses ignore return values in non-critical paths; TX queue logic mixes spinlocks, mutexes, completions, and SRCU, so lock ordering matters; `wilc_wlan_handle_txq()` is the key integration hotspot because it converts queued packets into VMM table entries and bus writes.
