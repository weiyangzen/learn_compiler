# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn20/dcn20_clk_mgr.c

Source group: `group-001381-fd000500f658`
Grouped report: `Docs/researches/groups/group-001381-fd000500f658_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn20/dcn20_clk_mgr.c`
Main DCN2/Navi10 clock manager. It defines register/mask tables, `dentist_get_did_from_divider()`, DPP DTO update helpers, and `dcn20_update_clocks_update_dentist()` which programs dentist dividers and handles the special “divider 127” corruption workaround by manipulating OTG FIFO error detection and pixel add/drop paths. `dcn2_update_clocks()` is the policy center: it tracks display count, DCF/deep-sleep/SOC/UCLK/P-state support, voltage requests through `pp_smu->nv_funcs`, DISP/DPP hard-min voltage level selection, dentist/DTO ordering, PSR wait-loop updates, plus FPGA and hardware-readback variants; study note is that later generations reuse these DTO/dentist helpers heavily, and risk is high due to many ordering-sensitive side effects across SMU, DCCG, stream encoders, and debug overrides.
