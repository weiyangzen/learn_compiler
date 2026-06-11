# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/mac.c

Source group: `group-002881-c147f042eda8`
Grouped report: `Docs/researches/groups/group-002881-c147f042eda8_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/mac.c`
- Purpose: low-level MAC/power/firmware-download/FIFO initialization logic for the chipset, including reserved-page memory layout and queue configuration.
- Channel/MAC setup: `rtw_set_channel_mac()` programs subchannel selection, RF mode width, MAC clocks, and CCK checking based on channel/bandwidth, with a simplified path for legacy `8051` firmware CPUs.
- Power sequencing: `rtw_mac_pre_system_cfg()`, `rtw_pwr_seq_parser()`, and `rtw_mac_power_switch()` execute chip-provided power command tables filtered by HCI type and cut version, including SDIO/PCIe-specific wake handling and polling retries.
- Firmware download: supports both modern DDMA-based multi-memory download (`__rtw_download_firmware`) and legacy paged download (`__rtw_download_firmware_legacy`). The modern path validates firmware size, backs up queue registers, resets platform state, downloads DMEM/IMEM/EMEM with checksum tracking, validates readiness, then reinitializes HCI state.
- TX/RX FIFO setup: `rtw_set_trx_fifo_info()` computes reserved/ac/public page regions; `priority_queue_cfg()` and `txdma_queue_mapping()` configure per-bus page tables and DMA queue mapping; `init_h2c()` initializes the H2C circular queue in reserved memory.
- Queue flushing: `rtw_mac_flush_queues()` translates mac80211 AC queues to hardware priority queues and polls until reserved pages are free, emitting debug logs on timeout when `drop == false`.
- Dependencies: chip tables/ops (`pwr_on_seq`, `rqpn_table`, `page_table`, `prioq_addrs`), HCI type/capabilities, firmware constants from `fw.h`, SDIO helpers, and generic register helpers from `hci.h`.
- Risks: many paths are bus- and chip-generation-specific; reserved-page accounting must stay consistent with `fw.c`; firmware download has many magic register sequences and limited recovery beyond toggling bits and returning errors.
- Study notes: the file is easiest to read in four slices: power-on, firmware download, TX/RX FIFO setup, and queue flushing.
