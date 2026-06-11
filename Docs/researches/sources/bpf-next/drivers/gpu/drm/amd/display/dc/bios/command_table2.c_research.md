# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table2.c

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/command_table2.c`
Newer firmware-parser command layer for ATOM master table v2.1 style layouts, with optional DMUB offload paths. It keeps the same general pattern as `command_table.c` but uses `GET_INDEX_INTO_MASTER_TABLE(...)`, newer payload structs, and `dc_wake_and_execute_dmub_cmd()` fast paths for DIG encoder/transmitter control, pixel clock, power gating, LVTMA control, and some clock info queries; `dal_firmware_parser_init_cmd_tbl()` installs only the subset supported here. Integration is broader because it touches `dc`, `dc_dmub_srv`, ACPI PHY-transition handling, and link state (`get_link_by_phy_id()`); notable risks are fallback handlers that return failure unless DMUB mode is enabled, a visible TODO stub for external encoder control, and tight ABI dependence on DMUB/ATOM payload packing.
