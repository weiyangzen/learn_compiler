# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_usb.h

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_usb.h`
Purpose: declarations for shared mt76x02 USB helpers covering MAC start, MCU transport, TX framing, and USB beacon scheduling. Important symbols: `mt76x02u_mac_start`, `mt76x02u_init_mcu`, `mt76x02u_mcu_fw_send_data`, `mt76x02u_tx_prepare_skb`, `mt76x02u_init_beacon_config`. Dependencies/integration: consumed by mt76x0 USB code and the shared USB core/MCU implementation. Risks/study notes: this header is the contract between family-specific USB frontends and the generic x02 USB backend.
