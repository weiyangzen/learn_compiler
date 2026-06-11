# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0.c

Source group: `group-001349-8b7ef135de66`
Grouped report: `Docs/researches/groups/group-001349-8b7ef135de66_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0.c`
- Purpose: JPEG v4.0 support with SR-IOV-specific MMSCH initialization and RAS poison query support.
- Important symbols: `jpeg_v4_0_start_sriov`, `jpeg_v4_0_hw_init`, `jpeg_v4_0_set_powergating_state`, `jpeg_v4_0_ring_reset`, `jpeg_v4_0_ras_hw_ops`, and `jpeg_v4_0_ip_block`.
- Configuration: one instance/one ring; VF mode changes doorbell index and bypasses normal power-gating transitions; MMSCH init table programs only ring base/size registers for VF setup.
- Dependencies/integration: depends on `mmsch_v4_0` structures/macros, SR-IOV checks, generic JPEG RAS framework, shared v2.0 ring helpers, and VCN 4.0 IRQ IDs.
- Risks: VF path sets `cur_state` to ungated unconditionally and avoids normal gating logic; MMSCH init validates both mailbox response and header status, but timeout/error handling is delicate; RAS enablement is conditional and late.
- Study notes: this is the first visible split between PF-style direct hardware init and VF-style scheduler-mediated init.
