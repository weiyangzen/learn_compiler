# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn35_clk_mgr.c

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn35_clk_mgr.c`
- Purpose: DCN3.5/3.5.1 clock manager with SMU-controlled display clocks, DTB handling, low-power/IPS hooks, host-router bandwidth notification, and DPM-table translation for newer memory-state formats.
- Important symbols: `dcn35_update_clocks`, `dcn35_init_clocks`, `dcn35_clk_mgr_construct`, `dcn35_clk_mgr_helper_populate_bw_params`, `dcn35_disable_otg_wa`, `dcn35_notify_host_router_bw`, `dcn35_save_clk_registers`, `dcn35_is_spll_ssc_enabled`, `translate_to_DpmClocks_t_dcn35`, FPGA variants, low-power/IPS helpers.
- Dependencies: `dcn35_smu.*`, `dcn31` DTB ref helper, `dcn20` DTO update patterns, DMUB command transport, link service for USB4 DPIA/128b132b checks, BIOS integrated info, GPU memory allocation, DCCG callbacks.
- Integration role: extends earlier family logic with DTB enable/disable validation, IPS support checks, host-router bandwidth reporting to PMFW, and dual DPM-table support for DCN3.5 vs 3.5.1.
- Risks: many hardware-specific workarounds and conditional paths. `destroy` frees watermark memory with `DC_MEM_ALLOC_TYPE_FRAME_BUFFER` while `construct` allocates GART memory for the same object, which looks inconsistent in the visible code. Several register definitions differ between 3.5 and 3.5.1, making the wrapper/translation path easy to break.
- Study notes: this file is the most feature-expanded post-3.2 manager in the subset. Focus on three areas: OTG disable rules for HPO/stream changes, DPM-table translation from mem-pstate format, and PMFW notifications for DTB and host-router bandwidth.
