# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/soc_and_ip_translator/dcn401/dcn401_soc_and_ip_translator.c

Source group: `group-001446-f2faa0a76c90`
Grouped report: `Docs/researches/groups/group-001446-f2faa0a76c90_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/soc_and_ip_translator/dcn401/dcn401_soc_and_ip_translator.c`
- Purpose: builds a runtime-correct DML2 SoC bounding box and IP capability view for DCN4.01 from static defaults plus live firmware/software data.
- Important symbols: `get_default_soc_bb`, `dcn401_convert_dc_clock_table_to_soc_bb_clock_table`, `dcn401_update_soc_bb_with_values_from_clk_mgr`, `dcn401_update_soc_bb_with_values_from_vbios`, `dcn401_update_soc_bb_with_values_from_software_policy`, `dcn401_get_soc_bb`, `dcn401_construct_soc_and_ip_translator`.
- Dependencies: static bounding-box data from `bounding_boxes/dcn4_soc_bb.h`, SMU/clock manager bandwidth tables, VBIOS bounding-box fields, software overrides in `dc->bb_overrides`, and DML2 structures/types.
- Integration role: supplies translator callbacks used by the generic `soc_and_ip_translator` factory so DML2 sees hardware-version-specific limits in a uniform form.
- Risks: repetitive per-clock translation logic is error-prone to maintain; `use_clock_dc_limits` can truncate tables mid-stream; `wck_ratio` population is conditional on `ENABLE_WCK`, so build configuration changes structure contents.
- Study notes: precedence is explicit and important: static defaults first, then clk_mgr, then VBIOS, then software policy overrides.
