# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/soc_and_ip_translator/dcn42/dcn42_soc_and_ip_translator.c

Source group: `group-001446-f2faa0a76c90`
Grouped report: `Docs/researches/groups/group-001446-f2faa0a76c90_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/soc_and_ip_translator/dcn42/dcn42_soc_and_ip_translator.c`
- Purpose: DCN4.2-specific translator for DML2 SoC bounding boxes and IP caps, with revised clock-table handling relative to DCN4.01.
- Important symbols: `get_default_soc_bb`, `dcn42_convert_dc_clock_table_to_soc_bb_clock_table`, `dcn42_update_soc_bb_with_values_from_clk_mgr`, `dcn42_get_soc_bb`, `dcn42_construct_soc_and_ip_translator`.
- Dependencies: `bounding_boxes/dcn42_soc_bb.h`, DCN401 helper functions for VBIOS/software-policy overlay, clock manager bandwidth tables, and DDR5-specific power management constants.
- Integration role: selected for `DCN_VERSION_4_2`; converts PMFW/SMU runtime clock information into the DML2 bounding-box model expected by bandwidth validation.
- Risks: `dc->clk_mgr->bw_params->vram_type` is dereferenced without a local null check after only checking SMU presence; fclk is reconstructed to satisfy a `>= 2x DCFCLK` heuristic rather than directly mirroring firmware levels; dispclk/dppclk are intentionally collapsed to fine-grain endpoints, which loses intermediate levels.
- Study notes: unlike DCN401, this code treats dispclk/dppclk as always fine-grain and also updates `soc_bb->vmin_limit.dispclk_khz`.
