# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c

Source group: `group-001383-5e31aad1bc10`
Grouped report: `Docs/researches/groups/group-001383-5e31aad1bc10_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`
- Purpose: full DCN4.01 clock-manager policy engine. It discovers PMFW clock states, computes watermark ranges, builds ordered update sequences, executes SMU/DCCG/DMCU actions, and owns clock-manager lifetime.
- Important symbols/configuration:
  - Register tables: `clk_mgr_regs_dcn401`, `clk_mgr_shift_dcn401`, `clk_mgr_mask_dcn401`.
  - Capability helpers: `dcn401_is_ppclk_dpm_enabled()`, `dcn401_is_ppclk_idle_dpm_enabled()`, `dcn401_is_df_throttle_opt_enabled()`.
  - DPM discovery: `dcn401_init_single_clock()` and `dcn401_get_memclk_states_from_smu()`.
  - Watermarks: `dcn401_build_wm_range_table()` and `dcn401_notify_wm_ranges()`.
  - Update orchestration: `dcn401_build_update_bandwidth_clocks_sequence()`, `dcn401_build_update_display_clocks_sequence()`, `dcn401_execute_block_sequence()`.
  - Clock-programming helpers: `dcn401_set_hard_min_by_freq_optimized()` and dentist/DTO update functions.
  - Construction/destruction: `dcn401_clk_mgr_construct()` allocates `bw_params` plus a GPU watermark table buffer.
- Dependencies: DCCG, legacy clock-manager helpers (`dcn20`, `dce100`, `dcn31`, `dcn32`), SMU message layer, BIOS spread-spectrum hooks, DM helpers, link service, DMCU, state/resource helpers, driver-if definitions.
- Integration role: this is the top-level adapter between `dc_state` bandwidth results and hardware/firmware state. It updates hardmins, DCF deep sleep, UCLK/FCLK P-state policy, DTB reference clock, DPP DTOs, DISPCLK dentist programming, PSR wait loops, and debug logging.
- Risks:
  - `DCN401_CLK_MGR_MAX_SEQUENCE_SIZE` is fixed at 30; sequence builders assume it is sufficient.
  - Several FCLK P-state message paths are commented out as unsupported, so FCLK handling is intentionally asymmetric versus UCLK.
  - `dcn401_are_clock_states_equal()` ignores some fields updated elsewhere, such as DTB, idle clocks, and SubVP-prefetch clocks.
  - Watermark notification only sends `WmSetting` and `Flags`, so the effective PMFW format is much thinner than earlier watermark structs.
  - `dcn401_set_hard_min_by_freq_optimized()` relies on returned-unit behavior from PMFW being consistent with its KHz comparisons.
- Study notes:
  - The update path is intentionally split into bandwidth clocks first, then display clocks.
  - Ordering is carefully tuned to avoid underflow: when lowering DPP clocks it updates DTOs before lowering ref clocks; when raising, it does the reverse.
  - DC mode support is modeled as per-clock soft maxima discovered from PMFW.
