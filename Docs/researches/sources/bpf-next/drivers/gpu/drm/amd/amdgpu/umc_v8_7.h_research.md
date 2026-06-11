# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v8_7.h

Source group: `group-001361-7c813125bbe8`
Grouped report: `Docs/researches/groups/group-001361-7c813125bbe8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v8_7.h`
Purpose: constants and exports for UMC v8.7.

Important symbols/configuration: HBM channel width, 2-channel x 8-UMC topology, per-channel offset, CE counter init constants, and the exported `umc_v8_7_channel_idx_tbl`.

Dependencies/integration: supports the v8.7 backend’s topology and counter logic.

Risks: limited to declarations/constants; the important correctness dependency is that the channel-index table match the hardware’s address interleave scheme.

Study notes: this header is mostly topology metadata; pair it with `umc_v8_7_convert_error_address()` to see how channel indices feed retired-page reconstruction.
