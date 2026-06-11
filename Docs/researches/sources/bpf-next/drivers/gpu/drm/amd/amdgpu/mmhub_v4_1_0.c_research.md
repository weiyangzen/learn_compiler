# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v4_1_0.c

Source group: `group-001352-abc599e23d42`
Grouped report: `Docs/researches/groups/group-001352-abc599e23d42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v4_1_0.c`
Purpose: MMHUB v4.1.0 implementation for newer SOC24-era hardware. Important symbols: `mmhub_client_ids_v4_1_0`; `mmhub_v4_1_0_get_invalidate_req()` ignores caller `flush_type` and forces legacy flush type `0`; fault-status parsing switches to `*_LO32` registers; `mmhub_v4_1_0_init()` exposes additional hub offsets such as `vm_contexts_disable` and `vm_l2_bank_select_reserved_cid2`; clock-gating uses DAGB misc registers instead of the older ATC-only path, with ATC code commented out via `#if 0`. Dependencies: SOC24 enums, MMHUB v4.1.0 register headers, SR-IOV guards. Integration role: updated chip-specific VM backend with newer register layout and different gating control. Risks: several code paths are partially disabled rather than removed, so intent is harder to trust; `get_clockgating()` is stubbed out under `#if 0`, making status reporting inert; forcing legacy invalidate semantics may matter if callers expect flush-type differentiation. Study notes: this file shows the register model transition from MMVM fault/status to LO32/HI32-style split and DAGB-based gating.
