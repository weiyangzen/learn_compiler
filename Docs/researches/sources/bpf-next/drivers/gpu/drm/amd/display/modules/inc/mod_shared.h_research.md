# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/inc/mod_shared.h

Source group: `group-001451-d5a37d44cf3b`
Grouped report: `Docs/researches/groups/group-001451-d5a37d44cf3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/inc/mod_shared.h`
- Purpose: small cross-module shared enums and structs for color transfer, VRR packet type, and LUT3D configuration.
- Important symbols: `color_transfer_func`, `vrr_packet_type`, `lut3d_control_flags`, `lut3d_settings`, and related gamut/rotation enums.
- Integration role: common type vocabulary used by FreeSync/info-packet and color-management related code.
- Risks/study notes: `lut3d_control_flags` is a bitfield union, so callers implicitly depend on compiler bitfield layout within the kernel build model.
