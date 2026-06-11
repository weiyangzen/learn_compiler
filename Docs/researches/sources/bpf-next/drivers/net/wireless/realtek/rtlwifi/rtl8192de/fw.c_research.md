# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/fw.c

Source group: `group-002867-134cb7c3da8b`
Grouped report: `Docs/researches/groups/group-002867-134cb7c3da8b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/fw.c`
Purpose: PCIe firmware download orchestration and reserved-page packet setup for firmware power-save/join operations.

Important symbols/configuration: `rtl92d_download_fw()` serializes multi-MAC firmware download with `globalmutex_for_fwdownload` and a shared in-progress bit at register `0x1f`. `_rtl92d_cmd_send_packet()` reuses the beacon queue for firmware command packets. `reserved_page_packet[]` contains canned beacon/PS-Poll/null/probe-response frames, and `rtl92d_set_fw_rsvdpagepkt()` patches addresses before sending them and notifying firmware via `H2C_RSVDPAGE`.

Dependencies/integration: builds on shared helpers from `fw_common.c` and uses PCI TX-ring details from `rtl_pci`. `rtl8192de/hw.c` triggers reserved-page programming during join-BSS report handling.

Risks/study notes: the reserved-page contents are literal frame images embedded in the driver; bugs here are hard to spot without frame-level inspection. Download coordination assumes the shared status bit and `REG_MCUFWDL` accurately reflect cross-MAC progress.
