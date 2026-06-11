## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/pcie.c`
- Purpose: PCIe transport implementation for `mwifiex`, covering probe/remove, suspend/resume, FLR recovery, DMA ring allocation, command/data/event I/O, firmware download, interrupt handling, and firmware/device dump flows.
- Important symbols/configuration: per-chip register maps in `mwifiex_reg_8766` / `8897` / `8997`; per-chip transport descriptors in `mwifiex_pcie8766` / `8897` / `8997`; `mwifiex_ids` PCI match table; `pcie_ops` callback table wiring this file into the core adapter interface.
- Data path: TX/RX/event rings are coherent DMA descriptor rings created by `mwifiex_pcie_create_*ring()`, populated by `mwifiex_init_*ring()`, and torn down by matching cleanup helpers. Command/response use dedicated DMA buffers via `mwifiex_pcie_alloc_cmdrsp_buf()`. Ring semantics differ across 8766 vs 8897/8997 through masks, rollover bits, and PFU descriptor formats.
- Power/reset integration: `mwifiex_pcie_suspend()` / `resume()` coordinate host sleep with firmware; `mwifiex_pm_wakeup_card()` polls for firmware wake interrupts; `mwifiex_pcie_reset_prepare()` / `reset_done()` integrate with PCI error recovery and optionally invoke the D3cold quirk path.
- Firmware lifecycle: `mwifiex_prog_fw_w_helper()` downloads firmware block-by-block using scratch registers and retry logic; `mwifiex_extract_wifi_fw()` strips combo images down to the Wi-Fi portion after FLR; `mwifiex_pcie_fw_dump()` reads firmware dump regions described by per-chip memory-type tables.
- Dependencies: Linux PCI/DMA/interrupt/workqueue/power-management APIs, plus many mwifiex core entry points such as `mwifiex_add_card`, `mwifiex_remove_card`, `mwifiex_send_cmd`, `mwifiex_handle_rx_packet`, `mwifiex_process_sleep_confirm_resp`, and firmware/debug helpers.
- Risks: heavy chip-specific pointer arithmetic and rollover rules make off-by-one regressions easy; DMA map/unmap ownership is split across async completion paths; interrupt/power-state interactions depend on sleep-cookie semantics; reset/device-dump work uses deferred work and shared flags, so teardown ordering matters.
- Study notes: start with `pcie_ops` to see the core-facing contract, then trace `mwifiex_init_pcie()` -> buffer/ring setup -> `mwifiex_pcie_host_to_card()` / `mwifiex_process_int_status()`; compare 8766 vs 8897/8997 register definitions to understand why descriptor and pointer logic branches so often.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/pcie.h`
- Purpose: PCIe transport header defining firmware names, PCI IDs, register offsets, interrupt bits, descriptor formats, per-chip register layout, and the `pcie_service_card` runtime state container.
- Important symbols/configuration: firmware path constants like `PCIE8766_DEFAULT_FW_NAME` and `PCIEUSB8997_FW_NAME_V4`; BAR2 scratch/interrupt register offsets; ring constants such as `MWIFIEX_MAX_TXRX_BD`, `MWIFIEX_MAX_EVT_BD`, and descriptor flag bits including rollover/start markers.
- Core structs: `mwifiex_pcie_card_reg` abstracts chip-specific register and ring encoding; `mwifiex_pcie_device` groups runtime capabilities; descriptor structs (`mwifiex_evt_buf_desc`, `mwifiex_pcie_buf_desc`, `mwifiex_pfu_buf_desc`) describe DMA ABI visible to firmware; `pcie_service_card` stores mapped BARs, DMA ring state, IRQ context, work flags, reset state, and quirk flags.
- Integration role: this header is the contract between PCIe transport code, quirk handling, and the rest of `mwifiex`; inline helpers `mwifiex_pcie_txbd_empty()` and `mwifiex_pcie_txbd_not_full()` encode chip-specific full/empty semantics used in the hot TX path.
- Dependencies: Linux PCI/completion/interrupt headers plus mwifiex core types from `decl.h` and `main.h`.
- Risks: many fields are effectively firmware ABI, so even small constant/layout changes can break transport; the inline queue-state logic differs between 8766 and 8897/8997 and is easy to misunderstand during debugging.
- Study notes: read this first when analyzing `pcie.c`; most “magic” register offsets, rollover bits, and ring behaviors are centralized here.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/pcie_quirks.c`
- Purpose: platform-specific PCIe reset quirks, currently focused on Microsoft Surface systems where normal FLR is insufficient for firmware recovery.
- Important symbols/configuration: `mwifiex_quirk_table` matches DMI vendor/product/SKU entries and sets `QUIRK_FW_RST_D3COLD`; `mwifiex_initialize_quirks()` records matched flags in `pcie_service_card->quirks`.
- Reset behavior: `mwifiex_pcie_reset_d3cold_quirk()` power-cycles both the Wi-Fi function and its upstream bridge by forcing D3cold then restoring D0, working around parent/child power-state mismatches seen on some systems.
- Dependencies: Linux DMI APIs and PCI power-management/state-save helpers; relies on `pcie_service_card` from `pcie.h`.
- Integration role: called from PCIe probe to set quirk flags and from `mwifiex_pcie_reset_prepare()` in `pcie.c` to replace ineffective FLR with a platform-specific recovery path.
- Risks: DMI matching is static and platform-specific; the bridge power-cycle path is invasive and assumes the upstream bridge is safe to toggle in tandem with the device.
- Study notes: this file is small but important for understanding why reset handling in `pcie.c` branches on `QUIRK_FW_RST_D3COLD`.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/pcie_quirks.h`
- Purpose: quirk interface header for PCIe-specific platform workarounds.
- Important symbols/configuration: defines `QUIRK_FW_RST_D3COLD` as the current quirk bit; declares `mwifiex_initialize_quirks()` and `mwifiex_pcie_reset_d3cold_quirk()`.
- Integration role: included by `pcie.c` to keep quirk detection and quirked reset behavior separated from the main transport logic.
- Dependencies: inherits PCIe transport types through `pcie.h`.
- Risks: quirk flags are plain bitfields with no namespacing beyond this header, so future additions should stay consistent with `pcie_service_card->quirks` usage.
- Study notes: minimal header; most meaning comes from the implementation in `pcie_quirks.c` and the call sites in `pcie.c`.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/scan.c`
- Purpose: scan orchestration and scan-response parsing for mwifiex, including security compatibility checks, scan command/TLV construction, legacy and extended scan response handling, background scan configuration, and current-BSS beacon preservation.
- Important symbols/configuration: scan sizing limits such as `MWIFIEX_MAX_CHANNELS_PER_SPECIFIC_SCAN`, `MWIFIEX_DEF_CHANNELS_PER_SCAN_CMD`, and `MAX_SCAN_CFG_ALLOC`; WPA/RSN cipher OUIs in `mwifiex_wpa_oui` / `mwifiex_rsn_oui`; `union mwifiex_scan_cmd_config_tlv` as the temporary build buffer for outbound scan commands.
- Scan build path: `mwifiex_config_scan()` assembles TLVs for SSIDs, BSSID filters, channel gaps, random MAC, HT capability, and vendor IEs; `mwifiex_scan_channel_list()` splits large channel sets into multiple firmware scan commands and chooses legacy vs extended scan command IDs based on `adapter->ext_scan`.
- Response path: `mwifiex_ret_802_11_scan()` parses legacy scan command responses, TLVs, and BSS descriptors; `mwifiex_handle_event_ext_scan_report()` parses event-driven extended scan results; `mwifiex_parse_single_response_buf()` extracts per-BSS data and informs cfg80211 with `cfg80211_inform_bss()`.
- Security/compatibility logic: `mwifiex_is_network_compatible()` and helpers evaluate WEP/WPA/WPA2/WAPI/open/ad-hoc cases and disable 11n when TKIP-only security would make HT invalid.
- Background/hidden-SSID behavior: the file supports background scan config/query/stop, tracks hidden SSIDs seen on passive/radar channels, and triggers follow-up active scans via `mwifiex_active_scan_req_for_passive_chan()`.
- Dependencies: mwifiex command/firmware/core helpers, cfg80211/mac80211 structures and scan APIs, and 11h/channel utilities such as `mwifiex_11h_get_csa_closed_channel()`.
- Risks: extensive manual TLV/IE walking means malformed firmware or beacon data can trigger subtle bounds issues; scan state is shared across queues, work, and cfg80211 callbacks; beacon-buffer pointer rebasing in `mwifiex_save_curr_bcn()` must stay consistent with stored offsets.
- Study notes: trace the normal path as `mwifiex_request_scan()` -> `mwifiex_scan_networks()` -> `mwifiex_config_scan()` / `mwifiex_scan_channel_list()` -> `mwifiex_ret_802_11_scan()` or `mwifiex_handle_event_ext_scan_report()`; separately study `mwifiex_update_bss_desc_with_ie()` because many later compatibility decisions depend on fields populated there.
