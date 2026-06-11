# Research: sources/bpf-next/drivers/gpu/drm/vkms/vkms_output.c

Source group: `group-001824-4bd9a138e331`
Grouped report: `Docs/researches/groups/group-001824-4bd9a138e331_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_output.c`
Purpose: top-level VKMS display-pipeline assembly from a validated `vkmsdev->config`. It creates planes, CRTCs, optional writeback, encoders, connectors, wires up masks, then resets mode config.

Important symbols/configuration: `vkms_output_init()` is the only function. It uses config iterators like `vkms_config_for_each_plane/crtc/encoder/connector`, resolves primary/cursor planes per CRTC, sets `possible_crtcs` and `possible_clones`, and conditionally calls `vkms_enable_writeback_connector()`.

Dependencies/integration: heavily depends on the VKMS config model (`vkms_config_*` helpers), plane/CRTC/connector init helpers, and DRM managed allocation/init helpers such as `drmm_kzalloc`, `drmm_encoder_init`, `drm_connector_attach_encoder`, `drm_mode_config_reset`. This is the integration point where abstract config objects become concrete DRM objects.

Risks/study notes: writeback init failure only logs and does not abort, unlike most other object init failures; that makes writeback optional by behavior, not just config. `possible_clones` handling explicitly links normal encoders and writeback encoders, so clone-mask correctness matters for userspace exposure. Study this together with `vkms_config_*` helpers and `vkms_enable_writeback_connector()`.
