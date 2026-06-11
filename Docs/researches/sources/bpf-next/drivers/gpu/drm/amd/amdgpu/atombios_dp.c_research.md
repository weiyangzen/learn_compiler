# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_dp.c

Source group: `group-001333-1ecd298d0a0d`
Grouped report: `Docs/researches/groups/group-001333-1ecd298d0a0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_dp.c`
- Implements ATOM-backed DisplayPort support: AUX transactions over ATOM tables, DPCD capability fetch, sink/panel mode probing, link-configuration selection, RX power control, and full link training.
- Important pieces are `amdgpu_atombios_dp_process_aux_ch()`, `amdgpu_atombios_dp_aux_transfer()`, `amdgpu_atombios_dp_get_dpcd()`, `amdgpu_atombios_dp_set_link_config()`, `amdgpu_atombios_dp_mode_valid_helper()`, and the training sequence helpers (`..._link_train_init/cr/ce/finish`). Dependencies include DRM DP helpers, ATOM command tables, DIG encoder setup helpers, and connector-private DPCD/link-state caches.
- Integration role: bridges standard DRM DP flows to older ATOM firmware command interfaces. Risks/study notes: AUX messages are limited to 16 payload bytes by the scratch-buffer protocol; supported link-rate search tops out at 5.4 Gbps; link training logic assumes classic TPS1/2/3 DP rather than newer UHBR-era flows.
