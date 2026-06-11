# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/pcie.c

Source group: `group-002829-371b2817acf4`
Grouped report: `Docs/researches/groups/group-002829-371b2817acf4_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/pcie.c`
- Purpose: PCIe transport implementation for `mwifiex`, covering probe/remove, suspend/resume, FLR recovery, DMA ring allocation, command/data/event I/O, firmware download, interrupt handling, and firmware/device dump flows.
- Important symbols/configuration: per-chip register maps in `mwifiex_reg_8766` / `8897` / `8997`; per-chip transport descriptors in `mwifiex_pcie8766` / `8897` / `8997`; `mwifiex_ids` PCI match table; `pcie_ops` callback table wiring this file into the core adapter interface.
- Data path: TX/RX/event rings are coherent DMA descriptor rings created by `mwifiex_pcie_create_*ring()`, populated by `mwifiex_init_*ring()`, and torn down by matching cleanup helpers. Command/response use dedicated DMA buffers via `mwifiex_pcie_alloc_cmdrsp_buf()`. Ring semantics differ across 8766 vs 8897/8997 through masks, rollover bits, and PFU descriptor formats.
- Power/reset integration: `mwifiex_pcie_suspend()` / `resume()` coordinate host sleep with firmware; `mwifiex_pm_wakeup_card()` polls for firmware wake interrupts; `mwifiex_pcie_reset_prepare()` / `reset_done()` integrate with PCI error recovery and optionally invoke the D3cold quirk path.
- Firmware lifecycle: `mwifiex_prog_fw_w_helper()` downloads firmware block-by-block using scratch registers and retry logic; `mwifiex_extract_wifi_fw()` strips combo images down to the Wi-Fi portion after FLR; `mwifiex_pcie_fw_dump()` reads firmware dump regions described by per-chip memory-type tables.
- Dependencies: Linux PCI/DMA/interrupt/workqueue/power-management APIs, plus many mwifiex core entry points such as `mwifiex_add_card`, `mwifiex_remove_card`, `mwifiex_send_cmd`, `mwifiex_handle_rx_packet`, `mwifiex_process_sleep_confirm_resp`, and firmware/debug helpers.
- Risks: heavy chip-specific pointer arithmetic and rollover rules make off-by-one regressions easy; DMA map/unmap ownership is split across async completion paths; interrupt/power-state interactions depend on sleep-cookie semantics; reset/device-dump work uses deferred work and shared flags, so teardown ordering matters.
- Study notes: start with `pcie_ops` to see the core-facing contract, then trace `mwifiex_init_pcie()` -> buffer/ring setup -> `mwifiex_pcie_host_to_card()` / `mwifiex_process_int_status()`; compare 8766 vs 8897/8997 register definitions to understand why descriptor and pointer logic branches so often.
