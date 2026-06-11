# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_1.c

Source group: `group-001345-8ef4e2f15ebe`
Grouped report: `Docs/researches/groups/group-001345-8ef4e2f15ebe_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_1.c`
- Purpose: multi-XCC GFXHUB implementation for GC 12.1, including per-XCC VM hub register programming, GART enable/disable across instance masks, fault policy updates, and XCP suspend/resume hooks.
- Important symbols/config: exported `gfxhub_v12_1_funcs` and `gfxhub_v12_1_xcp_funcs`; helpers are consistently split into `xcc_...` variants taking an `xcc_mask`. Supports `pdb0_bo`-backed VMID0 page tables, 64-bit FB-location registers, and separate LO32/HI32 fault-control registers.
- Dependencies: `amdgpu`, `amdgpu_xcp`, `gfxhub_v12_1.h`, GC 12.1 register headers, `soc_v1_0_enum.h`, `soc15_common.h`, and `for_each_inst`/`NUM_XCC` style helpers.
- Integration role: this is the first gfxhub file in the set that is explicitly partition/XCC aware; it initializes `adev->vmhub[AMDGPU_GFXHUB(i)]` per instance and exposes XCP resume/suspend so partition management can reprogram only selected hubs.
- Risks: more state combinations than older gfxhub files due to XCC masks, SR-IOV, `pdb0_bo`, and XCP resume flows; comments note missing support for full 64-bit fault-status interpretation; many `TODO` notes signal unfinished review areas.
- Study notes: focus on `gfxhub_v12_1_xcc_gart_enable()`, `gfxhub_v12_1_xcc_set_fault_enable_default()`, and `gfxhub_v12_1_xcc_init()` to understand the multi-instance model. This file is the clearest bridge between VM setup and XCP partitioning.
