# Research: sources/bpf-next/drivers/bluetooth/btmtk.c

Source group: `group-001073-da25850831eb`
Grouped report: `Docs/researches/groups/group-001073-da25850831eb_research.md`

## `sources/bpf-next/drivers/bluetooth/btmtk.c`
- Purpose: shared MediaTek Bluetooth support library, mainly for USB transport but also generic firmware/coredump helpers reused by other MediaTek drivers.
- Important symbols/configuration: firmware naming helpers (`btmtk_fw_get_filename()`), two firmware download engines (`btmtk_setup_firmware()` and `btmtk_setup_firmware_79xx()`), coredump helpers (`btmtk_register_coredump()`, `btmtk_process_coredump()`), USB WMT command/event handling under `CONFIG_BT_HCIBTUSB_MTK`.
- Firmware logic: legacy downloads stream the image after skipping a 30-byte header; 79xx downloads parse `btmtk_patch_header`, `btmtk_global_desc`, and per-section `btmtk_section_map`, including MT6639-specific filtering on `dlmodecrctype`.
- USB integration role: `btmtk_usb_hci_wmt_sync()` sends vendor WMT HCI commands, polls a vendor control endpoint for WMT events, decodes operation-specific completion state, and is the backbone for setup/reset flows; `btmtk_usb_setup()` selects firmware by device ID and enables Bluetooth protocol.
- Dependencies: HCI core, firmware loader, USB control/interrupt URBs, delayed coredump helpers, `readx_poll_timeout`, and MediaTek protocol definitions from `btmtk.h`.
- Risks: WMT completion depends on sideband event polling and flag synchronization; USB autosuspend is manually pinned during WMT exchange; device-ID probing has several fallback paths including a VID/PID-based MT6639 workaround; ISO-over-interrupt support pads packets to a fixed threshold and assumes endpoint/interface discovery succeeds.
- Study notes: this file is the protocol center for MediaTek. Transport drivers mostly supply the `wmt_cmd_sync` implementation and then reuse these helpers for firmware, reset, and coredump behavior.
