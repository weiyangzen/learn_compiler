# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c

Source group: `group-001383-5e31aad1bc10`
Grouped report: `Docs/researches/groups/group-001383-5e31aad1bc10_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
- Purpose: DCN4.2 clock-manager implementation for both ASIC and FPGA-like flows, including SMU control, CLIP-based clock readback, watermark programming, and DMCUB notification.
- Important symbols/configuration:
  - `dcn42_has_active_display()` decides whether the system can enter/display low power by counting active streams and enabled DIGs.
  - `dcn42_get_clock_freq_from_clkip()` derives current clock frequencies from `CLK8_CLK*_CURRENT_CNT` and `TIMER_THRESHOLD`.
  - `dcn42_update_clocks()` manages z-state policy, DTBCLK enable/disable, hard-min DCFCLK, deep-sleep DCFCLK, DISPCLK/DPPCLK ordering, and DMUB `NOTIFY_CLOCKS`.
  - `dcn42_get_smu_clocks()` DMA-pulls `DpmClocks_t_dcn42` and populates `bw_params`, including reversed memory-Pstate ordering and fixed `dtbclk`.
  - `dcn42_build_watermark_ranges()` and `dcn42_notify_wm_ranges()` build/upload watermark rows.
  - `dcn42_update_clocks_fpga()` is a separate path that bypasses PMFW and programs a fixed simulation-oriented clock model.
- Dependencies: `dcn42_smu.h`, `clk_mgr_internal.h`, `dce100`/`dcn20`/`dcn30`/`dcn31`/`dcn35` helpers, DM helpers, DMUB service, BIOS integrated info, link service, register headers for CLKIP and DCN blocks.
- Integration role: top-level policy layer for DCN4.2; it translates DML bandwidth results into SMU commands, DTO updates, low-power policy, and debug snapshots.
- Risks:
  - `dcn42_notify_wm_ranges()` returns early when `wm_table.entries[WM_A].valid == true`; given the later code sets those entries valid before upload, this looks fragile for repeat notifications.
  - `dcn42_bw_params` is a file-global static object reused across instances.
  - `dcn42_get_smu_clocks()` is invoked more than once during construction when SMU is present.
  - DTB DTO update is a no-op here, so DTB state changes rely entirely on PMFW/hardware behavior.
  - The file still carries porting TODOs and reuse from older generations, so some behavior is transitional.
- Study notes:
  - This generation measures clocks from CLKIP counters instead of dentist-only derivation.
  - The low-power path sends `display_idle_optimization` flags rather than directly forcing every clock.
  - FPGA mode deliberately ties `fclk` and `dppclk` together because both ride the same SCEMI clock.
