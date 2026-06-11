# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser.c

Source group: `group-001379-28ac30415340`
Grouped report: `Docs/researches/groups/group-001379-28ac30415340_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser.c`
- Purpose: legacy ATOM BIOS parser for older AMD display BIOS layouts. It constructs a `dc_bios` implementation, exposes `dc_vbios_funcs`, parses object/data tables, and dispatches BIOS command-table operations through `bp->cmd_tbl`.
- Important symbols: `bios_parser_create`, `bios_parser_construct`, `vbios_funcs`, `DATA_TABLES(table)`, `GET_IMAGE`, `BP_FROM_DCB`, `get_firmware_info_v1_4/v2_1/v2_2`, `get_ss_info_v3_1`, `bios_parser_get_embedded_panel_info`, `construct_integrated_info`.
- Configuration/data model: assumes pre-ATOM 2.2 ROM headers (`tbl_rev.major >= 2 && tbl_rev.minor >= 2` rejects), uses `ATOM_MASTER_DATA_TABLE`, and switches on table revisions for `FirmwareInfo`, `ASIC_InternalSS_Info`, `LCD_Info`, `IntegratedSystemInfo`, `GPIO_Pin_LUT`, `GPIO_I2C_Info`, and object header v1.1/v1.3.
- Dependencies: kernel allocators and endian helpers, ATOM BIOS structs/macros from `atom.h`, display-core types in `dc_bios_types.h`, object-ID conversion from `bios_parser_common.c`, image access/scratch register helpers from `bios_parser_helper.c`, and command-table initializers in `command_table*.h`.
- Integration role: central bridge between raw BIOS image bytes and higher display code. It populates connector/object topology, I2C/HPD GPIO wiring, spread-spectrum policy, panel timings, firmware clocks, integrated-system metadata, bracket/slot layout, and forwards operational requests like encoder/transmitter control and PLL programming.
- Risks: heavy reliance on walking variable-length BIOS records with manual size checks; malformed table sizes or offsets can return `BP_RESULT_BADBIOSTABLE` or silently drop features. Several behaviors are conservative fallbacks rather than exact data (`THREE_PERCENT_OF_10000` for external SS). `bios_parser_dac_load_detection` mutates scratch registers and depends on BIOS side effects. Object lookup only supports types explicitly handled by `get_bios_object`.
- Study notes: trace from `bios_parser_construct` into `vbios_funcs`; then focus on three clusters: object/path discovery (`get_bios_object`, `get_src_obj_list`), table revision dispatch (`bios_parser_get_firmware_info`, spread-spectrum/panel/integrated info helpers), and command forwarding (`bp->cmd_tbl.*`). The file is effectively the old-parser control plane.
