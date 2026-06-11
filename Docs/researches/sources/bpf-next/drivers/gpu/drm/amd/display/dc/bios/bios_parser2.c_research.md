# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser2.c

Source group: `group-001379-28ac30415340`
Grouped report: `Docs/researches/groups/group-001379-28ac30415340_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser2.c`
- Purpose: newer “firmware parser” for ATOM 2.2+ BIOS layouts, using `atomfirmware.h` structures and newer display-object path tables (`display_object_info_table_v1_4/v1_5`).
- Important symbols: `firmware_parser_create`, `bios_parser2_construct`, `vbios_funcs`, `DATA_TABLES(table)`, `get_bios_object`/`get_bios_object_from_path_v3`, revision-specific readers for firmware (`v3.1`..`v3.5`), display controller info (`v4.1`..`v4.5`), integrated info (`v1.11`, `v2.1`, `v2.2`), VRAM/UMC info, connector caps/speed caps, LTTPR support, and board-layout parsing.
- Configuration/data model: requires ROM header revision `>= 2.2`; switches on object-info minor `4` vs `5`, `dce_info` revisions `4.1`..`4.5`, `firmwareinfo` revision `3.x`, `smu_info`, `integratedsysteminfo`, `vram_info`, and `umc_info`. Many features are only available on specific revision branches.
- Dependencies: same helper stack as the old parser, but with newer ATOM firmware type definitions (`atomfirmware.h`, `ObjectID.h`) and separate command-table helpers (`command_table2.h`, `command_table_helper2.h`).
- Integration role: preferred parser path from `dal_bios_parser_create`; populates `fw_info`, `integrated_info`, `vram_info`, `bb_info`, connector topology, connector/encoder capabilities, LTTPR policy, and hardware programming callbacks for newer ASIC generations.
- Risks: many functions use `static enum bp_result result`, which is unnecessary shared state and potentially unsafe/reentrancy-hostile. Some paths are deliberately incomplete (`bios_parser_get_ss_entry_number` hardcodes `1`, `bios_parser_pack_data_tables` returns `0`, generic I2C mapping only fills `clk_a_*`). `get_src_obj` comments admit missing `break` behavior. The visible `get_integrated_info_v2_2` snippet contains an incomplete assignment (`info->edp1_info.edp_bootup_bl_level =`), which is a direct code-integrity red flag in the provided text.
- Study notes: understand this file as the new-format analogue of `bios_parser.c`, but with path-centric topology rather than separate object tables. Revision branching is denser here; the fastest way to study it is by following constructor -> `vbios_funcs` -> revision-specific table readers.
