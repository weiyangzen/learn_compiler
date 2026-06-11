# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce/dce_hwseq.c

Source group: `group-001425-57f6994174d6`
Grouped report: `Docs/researches/groups/group-001425-57f6994174d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce/dce_hwseq.c`
Purpose: Core reusable DCE/DCN hardware-sequencer helpers for front-end clocks, pipe update locking, blender mode programming, basic clock-gating power-up policy, clock-source switching, and LUT-use policy.

Important symbols/configuration: `dce_enable_fe_clock` toggles `DCFE_CLOCK_ENABLE`; `dce_pipe_control_lock` manages `BLND_V_UPDATE_LOCK` fields and applies a blanking guard plus a `blnd_crtc_trigger` workaround; `dce60_pipe_control_lock` is a no-op because DCE6 lacks the register; `dce_set_blender_mode` programs `BLND_MODE`, feedthrough, alpha, and multiplied mode; `dce_clock_gating_power_up` chooses between TODO stubs and direct SRAM/underlay clock enabling; `dce_crtc_switch_to_clk_src` selects DP DTO, combo PHY PLL, or legacy PLL sources; `dce_use_lut` restricts LUT use to 8-bit ARGB/ABGR8888 formats.

Dependencies/integration: Uses `reg_helper.h`, `hw_sequencer_private.h`, and display core types. These are low-level utility routines shared across multiple generation-specific sequencers.

Risks/study notes: Several helpers contain hardware workarounds and register-preserve sequences, so partial rewrites are risky. The light-sleep helpers are TODO stubs, meaning the “enable” side of `dce_clock_gating_power_up` is intentionally incomplete in this file.
