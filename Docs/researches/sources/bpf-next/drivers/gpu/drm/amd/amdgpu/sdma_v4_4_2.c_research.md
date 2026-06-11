# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v4_4_2.c

Source group: `group-001356-28b656a820f0`
Grouped report: `Docs/researches/groups/group-001356-28b656a820f0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v4_4_2.c`
- Purpose: SDMA v4.4.2+ implementation for newer multi-instance/MCM GPUs. It largely follows v4.0 structure but adds per-AID instance mapping, queue-level reset/restore, XCP suspend/resume hooks, newer RAS/ACA handling, and reset-mask policy.
- Important symbols/config: `sdma_reg_list_4_4_2[]` drives IP dumps; `sdma_v4_4_2_get_reg_offset()` uses `GET_INST(SDMA0, instance)` for physical-instance routing; `MODULE_FIRMWARE("amdgpu/sdma_4_4_2.bin" ... )` lists shared firmware names; `sdma_v4_4_2_ip_block` and `sdma_v4_4_2_xcp_funcs` export block and partition hooks.
- Ring/reset model: gfx and page ring funcs support 64-bit pointers and queue reset via `.reset = sdma_v4_4_2_reset_queue`; queue stop caches `cached_rptr` and marks `gfx_guilty/page_guilty` based on `*_CONTEXT_STATUS.SELECTED`; restore replays cached pointers so non-guilty queues continue, while guilty queues skip bad commands by advancing RPTR to WPTR.
- Firmware/lifecycle: early init loads firmware context, installs ring/buffer/VM/IRQ/RAS ops, and currently leaves page queues disabled because `sdma_v4_4_2_fw_support_paging_queue()` always returns false; late init updates supported reset types only after SMU capability setup; hw init/hw fini/start paths work on instance masks with `for_each_inst`.
- IRQ/integration: trap/ECC/VM-hole/doorbell-invalid/poll-timeout/SRBM-write/context-empty IRQs are registered per instance-in-AID; trap routing must combine `client_id` with `entry->node_id` and stored `aid_id` to find the real logical SDMA instance; XCP hooks allow suspend/resume of an instance mask instead of the whole block.
- RAS handling: `sdma_v4_4_2_ras` uses generic instance-aware RAS register lists for uncorrectable error status, per-memory-block naming, reset/query helpers, and ACA binding through `sdma_v4_4_2_ras_late_init`; CE handling comes from ACA bank parsing rather than the older EDC-counter approach.
- Dependencies: broader than older versions, including `amdgpu_xcp.h`, `amdgpu_reset.h`, DPM reset hooks, SMUIO socket/die info, ACA interfaces, and KFD suspend/resume during queue reset.
- Risks: several core areas are still stubs (`sdma_v4_4_2_inst_rlc_stop`, `sdma_v4_4_2_init_pg`, `sdma_v4_4_2_soft_reset`); page queues are effectively disabled by policy; per-queue reset depends on exact GC IP version, MEC firmware, DPM support, and debug flags; interrupt-to-instance resolution is more complex and easy to mis-handle on multi-AID systems.
- Study notes: this file is the clearest place to study amdgpu’s queue-level recovery story; contrast its mask-based helpers with the simpler all-instance loops in v4.0, and note that SR-IOV remaps some client IDs in `sdma_v4_4_2_irq_id_to_seq()`.
