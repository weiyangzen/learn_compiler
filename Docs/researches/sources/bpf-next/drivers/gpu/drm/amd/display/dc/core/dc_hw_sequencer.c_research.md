# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_hw_sequencer.c

Source group: `group-001385-06a2601353a5`
Grouped report: `Docs/researches/groups/group-001385-06a2601353a5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_hw_sequencer.c`

- Purpose: central AMD DC hardware-sequencing utility/dispatcher file. It maps abstract update intents into ordered hardware block operations, provides many tiny wrapper helpers around per-block function tables, and also carries display-debug “visual confirm” color logic plus color-space/CSC lookup tables.
- Important symbols/configuration:
  - `black_color_format[]`, `output_csc_matrix[]`, `find_color_matrix()`, `color_space_to_black_color()`: static policy tables translating `enum dc_color_space` into black levels and 3x4 output CSC register payloads.
  - `hwss_build_fast_sequence()`: builds an imperative `block_sequence[]` for fast plane/stream updates, including DMUB lock/unlock, plane addr updates, TF/CSC/gamut programming, and manual trigger steps.
  - `hwss_execute_sequence()`: giant switch-based executor for `enum block_sequence_func`, routing each step to `dc->hwss`, `hws->funcs`, or block-local function tables (`hubp`, `dpp`, `mpc`, `tg`, `dccg`, `dsc`, `hubbub`, `opp`, `abm`, `dwbc`, `mcif_wb`).
  - Many `hwss_add_*()` helpers: bounded append helpers for sequence construction. These are effectively the ABI for higher-level code that wants declarative sequencing without open-coding param packing.
  - Visual confirm helpers: `get_*_visual_confirm_color()` encode hardware/debug state into border colors for MPC tree topology, surface format, HDR mode, SmartMux, VABC/backlight type, SubVP/MCLK switching, cursor, DCC/mcache, tiling, and refresh-rate range.
  - Synchronization/wait helpers: `hwss_wait_for_blank_complete()`, `hwss_wait_for_all_blank_complete()`, `hwss_wait_for_odm_update_pending_complete()`, `hwss_wait_for_no_pipes_pending()`, `hwss_wait_for_outstanding_hw_updates()`.
- Dependencies visible here:
  - Heavy reliance on per-block vtables from included core headers: `timing_generator`, `hubp`, `dpp`, `mpc`, `opp`, `dsc`, `dccg`, `abm`, `hubbub`, `dwbc`, `mcif_wb`.
  - Uses `dc_state`/`pipe_ctx` topology links (`top_pipe`, `bottom_pipe`, `next_odm_pipe`, `prev_odm_pipe`) and state helpers such as `dc_state_get_pipe_subvp_type()`, `dc_state_get_paired_subvp_stream()`, `dc_state_is_fams2_in_use()`, `resource_is_pipe_type()`.
  - DMUB integration is explicit: `dc_wake_and_execute_dmub_cmd()`, `dc_dmub_srv_subvp_save_surf_addr()`, lock-manager checks from `dmub_hw_lock_mgr_does_link_require_lock()`.
- Integration role:
  - This is the glue layer between DC state transitions and actual hardware programming order. Other DCN generation-specific code can enqueue generic steps, then reuse the common executor.
  - The file also acts as a shared policy point for debug visualization and default CSC/black-color selection, so both functional programming and observability/debugging meet here.
- Risks and sharp edges:
  - `hwss_build_fast_sequence()` appends many steps with no visible bounds check against `MAX_HWSS_BLOCK_SEQUENCE_SIZE`; helper adders check bounds, but this hot path does not.
  - `get_color_space_type()` has a suspicious unreachable branch: `COLOR_SPACE_YCBCR709` is already handled by `is_ycbcr709_type()`, so the later `COLOR_SPACE_YCBCR709_BLACK_TYPE` fallback for `COLOR_SPACE_YCBCR709` cannot win.
  - `output_csc_matrix[]` includes a visible `TODO: correct values below` for limited YCbCr entries; callers may be using knowingly provisional coefficients.
  - Many visual confirm helpers do partial field assignment only; they assume `struct tg_color` is zero-initialized by the caller.
  - `get_refresh_rate_confirm_color()` ignores its `color` output parameter and writes `pipe_ctx->visual_confirm_color` directly; that is either intentional special casing or a parameter/implementation mismatch.
  - Several wrappers dereference function tables with minimal guarding, so correctness depends on generation-specific init populating the relevant hooks.
- Study notes:
  - Read this file in two passes: first the sequence builder/executor pair, then the `hwss_add_*`/`hwss_*` wrapper pairs.
  - The `pipe_ctx` traversal patterns matter: ODM walks via `next_odm_pipe`, MPC stacking via `bottom_pipe`, desktop/root selection via `top_pipe`.
  - `p_state_type` and visual-confirm colors are a practical map of SubVP/FPO/MCLK-switching state semantics.
