# Research: sources/bpf-next/drivers/bluetooth/btrtl.c

Source group: `group-001074-5708da9d71c6`
Grouped report: `Docs/researches/groups/group-001074-5708da9d71c6_research.md`

## `sources/bpf-next/drivers/bluetooth/btrtl.c`
- Purpose: Realtek Bluetooth support layer shared by transports. It identifies the controller, loads matching firmware/config blobs, parses Realtek patch formats, downloads firmware over HCI vendor commands, exposes UART config parsing, and sets Realtek-specific HCI quirks/coredump metadata.
- Important symbols/config:
  - `ic_id_table[]`: central chip match table keyed by `lmp_subver`/`hci_rev`/`hci_ver`/`hci_bus`/optional `chip_type`, plus firmware/config filenames and capability flags.
  - `struct btrtl_device_info`: runtime state for one controller, including selected `ic_info`, ROM version, firmware/config buffers, parsed subsections, project/key IDs, and `drop_fw` retry state.
  - Firmware parsing paths: legacy EPATCH via `rtlbt_parse_firmware()`, v2 section/subsection format via `rtlbt_parse_firmware_v2()` and `btrtl_parse_section()`.
  - Download path: `rtl_download_firmware()` fragments data into `RTL_FRAG_LEN` chunks and sends vendor opcode `0xfc20`.
  - Setup entry points exported to other drivers: `btrtl_initialize()`, `btrtl_download_firmware()`, `btrtl_set_quirks()`, `btrtl_setup_realtek()`, `btrtl_shutdown_realtek()`, `btrtl_get_uart_settings()`.
- Dependencies/integration:
  - Heavy use of HCI core sync command helpers like `__hci_cmd_sync()`, `__hci_cmd_send()`, quirk setters, and devcoredump helpers.
  - Uses firmware loader API for `rtl_bt/*.bin`.
  - Integrates with transport drivers through exported symbols; `btusb.c` is the visible consumer here.
  - Shares private per-device state with transport via `struct btrealtek_data` from `btrtl.h`.
- Risks:
  - Firmware parsing is format-sensitive and pointer-heavy; malformed lengths/signatures/project IDs can fail setup or hit error paths.
  - Matching logic is table-driven and brittle: wrong `ic_id_table` entry or missing match silently changes firmware selection or skips upload.
  - `drop_fw` retry sends vendor opcode `0xfc66` then re-probes version; that state machine is easy to misread during debugging.
  - UART config parser assumes vendor config layout and only looks for offset `0xc`.
- Study notes:
  - Read control flow in order: `btrtl_initialize()` -> `rtl_load_file()` -> `btrtl_download_firmware()` -> `btrtl_set_quirks()`.
  - For Realtek USB bring-up in this subset, pair this file with `btusb_setup_realtek()` in `btusb.c`.
  - The `project_id` mapping in `rtlbt_parse_firmware()` is the bridge between patch metadata and chip-family-specific quirks.
