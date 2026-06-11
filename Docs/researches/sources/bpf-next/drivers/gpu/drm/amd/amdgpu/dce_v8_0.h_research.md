# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/dce_v8_0.h

Source group: `group-001337-24f816f90142`
Grouped report: `Docs/researches/groups/group-001337-24f816f90142_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/dce_v8_0.h`
Purpose: public declarations for the DCE 8.x display block implementation.

Important symbols/configuration:
- Exports `dce_v8_0_ip_block`, `dce_v8_1_ip_block`, `dce_v8_2_ip_block`, `dce_v8_3_ip_block`, `dce_v8_5_ip_block`.
- Declares `dce_v8_0_disable_dce(struct amdgpu_device *adev)`.

Dependencies:
- Relies on `struct amdgpu_ip_block_version` and `struct amdgpu_device` being defined elsewhere.

Integration role:
- Lets ASIC selection / init code bind the right DCE IP block revision without including the `.c` file.
- Exposes the pre-driver-display shutdown helper.

Risks:
- Minimal surface; correctness depends entirely on matching definitions in `dce_v8_0.c`.

Study notes:
- This header is a version-export shim, not a behavior definition.
