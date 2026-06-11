# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v7_0.h

Source group: `group-001342-66fe0132be7f`
Grouped report: `Docs/researches/groups/group-001342-66fe0132be7f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v7_0.h`

Purpose: Minimal public header for the GFX7 backend, exposing IP block descriptors and one MQD programming helper to other AMDGPU compilation units.

Important symbols/configuration:
- Exports `gfx_v7_1_ip_block`, `gfx_v7_2_ip_block`, `gfx_v7_3_ip_block` as the registration points for the shared `gfx_v7_0` implementation.
- Forward-declares `struct amdgpu_device` and `struct cik_mqd`.
- Declares `int gfx_v7_0_mqd_commit(struct amdgpu_device *adev, struct cik_mqd *mqd);`.

Dependencies:
- Depends only on the existence of AMDGPU core types and the CIK MQD structure definition elsewhere.
- Intended to keep compile-time coupling low by using forward declarations instead of pulling in full headers.

Integration role:
- Lets the rest of the driver select the correct IP block version for GFX7.1/7.2/7.3 devices.
- Makes `gfx_v7_0_mqd_commit` callable outside this C file, suggesting MQD programming may be shared with adjacent code paths.

Risks:
- Very thin interface surface means most implementation detail remains private, which is good for encapsulation but makes cross-file usage patterns non-obvious from the header alone.
- ABI surface is small but low-level: `gfx_v7_0_mqd_commit` writes hardware queue registers, so callers must ensure correct SRBM/HQD context.

Study notes:
- Treat this header as a linkage map, not a behavioral spec.
- The meaningful detail is that one implementation file serves three IP minor versions and exposes MQD commit as the only direct helper.
