# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v6_1.h

Source group: `group-001361-7c813125bbe8`
Grouped report: `Docs/researches/groups/group-001361-7c813125bbe8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v6_1.h`
Purpose: constants and exports for the UMC v6.1 RAS backend.

Important symbols/configuration: channel width, channel/instance counts, total channel count, per-channel register offsets for VG20/Arcturus, CE counter thresholds/init, `extern struct amdgpu_umc_ras umc_v6_1_ras`, and exported `umc_v6_1_channel_idx_tbl`.

Dependencies/integration: included by users needing topology constants or the versioned function table.

Risks: channel table dimensions and offset constants must match the register and topology assumptions in `umc_v6_1.c`.

Study notes: pair this header with the `.c` file’s `get_umc_6_reg_offset()` and channel mapping logic.
