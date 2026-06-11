# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce60/dce60_hwseq.c

Source group: `group-001426-2e9302b25a1e`
Grouped report: `Docs/researches/groups/group-001426-2e9302b25a1e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce60/dce60_hwseq.c`
- Purpose: DCE6 backport/specialization that reuses DCE11 sequencing where possible but replaces front-end and FBC behavior to match older hardware without blender/bottom-pipe semantics.
- Important symbols/config:
  - `dce60_should_enable_fbc()` / `dce60_enable_fbc()` replicate FBC gating logic with simpler conditions than DCE11.
  - Front-end overrides: `dce60_set_default_colors()`, `dce60_program_surface_visibility()`, `dce60_program_scaler()`, `dce60_program_front_end_for_pipe()`, `dce60_apply_ctx_for_surface()`.
  - Constructor overrides:
    - `enable_display_power_gating = dce100_enable_display_power_gating`
    - `apply_ctx_for_surface = dce60_apply_ctx_for_surface`
    - `cursor_lock`/`pipe_control_lock = dce60_pipe_control_lock`
    - bandwidth and DCC reset helpers from DCE100.
- Dependencies/integration:
  - Mixes DCE11 base sequencing with DCE100 helpers and DCE6-specific register headers.
  - Integration difference is mostly in plane/front-end programming, not global state commit.
- Risks:
  - Explicitly assumes “DCE6 has no bottom_pipe and no Blender HW”; any accidental reuse of newer multi-pipe assumptions would be wrong here.
  - Duplicates chunks of DCE11 front-end programming; maintenance drift between variants is likely.
  - `DC_LOGGER_INIT()` is defined empty in this file, which is a local compatibility shortcut rather than standard logging setup.
- Study notes:
  - Compare `dce60_program_surface_visibility()` with DCE11’s version to understand the hardware model difference.
  - This file is useful for spotting which display pipeline features first appear after DCE6.
