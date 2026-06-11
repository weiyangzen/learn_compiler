# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_audio.c

Source group: `group-001787-84cabc946fc7`
Grouped report: `Docs/researches/groups/group-001787-84cabc946fc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_audio.c`
- Purpose: HDMI/DP audio orchestration for DCE2+ Radeon GPUs, including per-generation function-table selection, ELD/SAD speaker data programming, ACR/DTO setup, infoframe programming, mute/DPMS handling, and Linux DRM audio-component binding.
- Important symbols/config: generation-specific `radeon_audio_basic_funcs`/`radeon_audio_funcs` tables (`r600_*`, `dce32_*`, `dce4_*`, `dce6_*`), pin inventory via `pin_offsets`, init/detect paths (`radeon_audio_init()`, `radeon_audio_detect()`), mode programming (`radeon_audio_hdmi_mode_set()`, `radeon_audio_dp_mode_set()`), ACR helpers (`radeon_audio_calc_cts()`, `radeon_audio_acr()`), and component callbacks (`radeon_audio_component_*`).
- Dependencies/integration: relies on encoder-private DIG/AFMT state, EDID parsing helpers (`drm_edid_to_sad`, speaker allocation, ELD access), ASIC-family audio backends in `dce6_afmt.h`/`evergreen_hdmi.h`, and the DRM component framework for HDA cooperation.
- Risks/study notes: audio enablement is connector-state-driven and pin-sharing aware; bugs can come from incorrect encoder-to-pin association rather than register programming. ACR falls back to computed CTS/N for uncommon clocks, so timing issues on odd modes likely involve this path.
