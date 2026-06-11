# Research: sources/bpf-next/drivers/net/wireless/microchip/wilc1000/netdev.c

Source group: `group-002846-8d51ebe67ca2`
Grouped report: `Docs/researches/groups/group-002846-8d51ebe67ca2_research.md`

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/netdev.c`
- Purpose: Linux net_device lifecycle, firmware loading/startup, IRQ/thread setup, TX queue management, RX delivery, and multi-interface bookkeeping.
- Important symbols: `wilc_mac_open()/wilc_mac_close()`, `wilc_wlan_initialize()/deinitialize()`, `wilc_mac_xmit()`, `wilc_frmw_to_host()`, `wilc_wfi_mgmt_rx()`, `wilc_netdev_ifc_init()`.
- Firmware/init path: selects firmware filename by chip ID, downloads it, waits for firmware sync, then applies a large default WID configuration in `wilc_init_fw_config()`.
- Dependencies/integration: ties cfg80211/HIF core to transport-independent WLAN core (`wilc_wlan_*` helpers not shown). Uses SRCU-protected `vif_list` for concurrent RX/TX and interface management.
- Risks: initialization/error-unwind path is long and stateful; MAC address uniqueness enforcement reads chip MACs from all VIFs; queue flow control is global across VIFs and may stop/wake all netdev queues together.
