# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn314/dcn314_clk_mgr.h

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn314/dcn314_clk_mgr.h`
- Purpose: public interface and private wrapper types for the DCN3.14 clock manager.
- Important symbols: `struct clk_mgr_dcn314`, `struct dcn314_smu_watermark_set`, `struct dcn314_ss_info_table`, plus prototypes for construct/destroy/init/update/equality/SSC-query helpers.
- Dependencies: embeds `struct clk_mgr_internal`; forward-declares `struct dcn314_watermarks`; uses `union large_integer` from shared headers.
- Integration role: gives the rest of DC a concrete clock-manager type with extra SMU watermark backing storage.
- Risks: minimal logic here, but the header exposes only a narrow API; many operational details are hidden in the `.c` and SMU headers.
- Study notes: useful as the map of what DCN3.14 adds beyond generic `clk_mgr_internal`: mainly watermark backing storage and SSC metadata.
