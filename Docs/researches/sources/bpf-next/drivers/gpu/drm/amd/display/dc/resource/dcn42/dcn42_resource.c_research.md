# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c

Source group: `group-001446-f2faa0a76c90`
Grouped report: `Docs/researches/groups/group-001446-f2faa0a76c90_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`
- Purpose: DCN4.2 display resource bring-up file. It defines register address tables, per-block constructors/destructors, ASIC capability defaults, bandwidth hooks, and the main `dcn42_resource_construct()` / `dcn42_create_resource_pool()` path.
- Important symbols: register-init macros (`SR`, `SRI`, `SRII`, `NBIO_SR`, etc.), capability/default structs (`res_cap_dcn42`, `plane_cap`, `debug_defaults_drv`, `config_defaults`), block creators such as `dcn42_hubbub_create`, `dcn42_hubp_create`, `dcn42_dpp_create`, `dcn42_link_encoder_create`, and dispatch tables `res_create_funcs` / `dcn42_res_pool_funcs`.
- Dependencies: extensive reuse of prior DCN generations for constructors and helpers (`dcn20/30/31/32/35/401`), DMUB feature blocks (`abm`, `psr`, `replay`), IRQ service, DML2 (`dml2_validate`, `dml2_reinit`, `dml2_prepare_mcache_programming`), link encoder assignment helpers, VM helper, and clock manager data.
- Integration role: this is the ASIC-specific glue between generic DC resource management and the concrete DCN4.2 hardware blocks. It fills `dc->caps`, `dc->config`, resource arrays, DML2 options, and per-pipe/per-link objects used by the rest of the display stack.
- Risks: heavy macro-expanded register lists are easy to drift from hardware headers; `dcn42_get_preferred_eng_id_dpia()` has no bounds check; `dcn42_link_enc_create_minimal()` relies on globally initialized `link_enc_regs`; IRQ destruction is performed inside the per-pipe loop; `dcn42_create_resource_pool()` allocates `sizeof(struct dcn401_resource_pool)` while returning a `dcn42_resource_pool`, which is worth auditing even if layouts currently match.
- Study notes: pipe fuse handling compresses physical pipe instances into dense pool slots via `j`, so pool index and HW instance can differ; `dcn42_build_pipe_pix_clk_params()` contains the TMDS/DP-specific pixel-per-cycle policy; bandwidth validation is delegated to DML2, with z-state policy added only in programming mode.
