# Research: sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/ext_caps.c

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/ext_caps.c`
- Purpose: parser for HCI extended capability blocks, including vendor-specific extensions.
- Important symbols: `CAP_HEADER_LENGTH`, `CAP_HEADER_ID`; parser tables `ext_capabilities[]` and `vendor_ext_caps[]`; `i3c_hci_parse_ext_caps()`.
- Core logic: iterates linearly through the extended-capability area, validates block length against a fixed end pointer, dispatches standard IDs to small parser helpers, and dispatches `0xc0..0xcf` to vendor handlers keyed by `hci->vendor_mipi_id`.
- Integration: hardware ID parsing stores vendor IDs and enables quirks such as `HCI_QUIRK_RAW_CCC` for NXP; transfer-mode/rate capabilities are currently logged but not used to drive command selection; auto-command/debug register bases are cached for later code.
- Risks/study notes: the scan limit is an arbitrary `0x1000` window; most capabilities are informational stubs; the NXP vendor handler writes `0xdeadbeef` to a register as an FPGA reset side effect, so parsing is not purely passive on that platform.
