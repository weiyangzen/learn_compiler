# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/inc/mod_freesync.h

Source group: `group-001451-d5a37d44cf3b`
Grouped report: `Docs/researches/groups/group-001451-d5a37d44cf3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/inc/mod_freesync.h`
- Purpose: public interface for the FreeSync/VRR module.
- Important symbols: `mod_freesync_config`, `mod_vrr_params`, nested `mod_vrr_params_btr`, `mod_vrr_params_fixed_refresh`, `mod_vrr_params_flip_interval`, and API functions such as `mod_freesync_build_vrr_infopacket` and `mod_freesync_build_vrr_params`.
- Dependencies: uses shared display-core types from `mod_shared.h`, `dc_stream_state`, `dc_plane_state`, and `dc_info_packet`.
- Integration role: defines how display code passes capability/configuration into the VRR logic and receives packet/timing adjustments back.
- Risks/study notes: header is interface-only here; `mod_freesync` and `mod_freesync_caps` are thin/legacy-looking, with an explicit TODO that old caps references should be removed.
