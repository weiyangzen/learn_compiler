# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v7_1.c

Source group: `group-001358-6e4f3c38ad0d`
Grouped report: `Docs/researches/groups/group-001358-6e4f3c38ad0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v7_1.c`
- Purpose: SDMA 7.1 implementation, structurally similar to 7.0 but adapted to GC 12.1 register layouts and multi-XCC/instance-mask operation. It adds XCP suspend/resume hooks and revises packet/register handling where the ABI changed.
- Important symbols/config:
  - Firmware declaration: `MODULE_FIRMWARE("amdgpu/sdma_7_1_0.bin")`.
  - Register addressing: `sdma_v7_1_get_reg_offset()` uses `GET_INST(SDMA0, instance)`, `xcc_id`, and `num_inst_per_xcc`; normal register writes/waits normalize offsets through `soc_v1_0_normalize_xcc_reg_offset()`.
  - Instance-scoped lifecycle: `sdma_v7_1_inst_start()`, `inst_enable()`, `inst_gfx_resume()`, `inst_load_microcode()`, `inst_free_ucode_buffer()`.
  - Ring functions: `sdma_v7_1_ring_funcs`; compared with 7.0, there is no `.emit_hdp_flush` entry.
  - VM helpers: `sdma_v7_1_vm_set_pte_pde()` explicitly programs PTE/PDE MTYPE/snoop bits and documents walker-fetch assumptions.
  - XCP hooks: `sdma_v7_1_xcp_resume()`, `sdma_v7_1_xcp_suspend()`, exported as `sdma_v7_1_xcp_funcs`.
- Dependencies:
  - AMDGPU core plus GC 12.1 register/IRQ headers: `gc_12_1_0_*`, `irqsrcs_gfx_12_1_0.h`, `soc_v1_0.h`.
  - Uses topology helpers/macros not present in 7.0 path: `GET_INST`, `for_each_inst`, `NUM_XCC`, `GENMASK`, `AMDGPU_MAX_SDMA_INSTANCES`.
  - Optional user queue hookup under `CONFIG_DRM_AMDGPU_NAVI3X_USERQ`.
- Integration role:
  - Supports per-instance bring-up/shutdown and XCC-aware ring naming/VM hub assignment (`sdmaX.Y` names, `AMDGPU_GFXHUB(xcc_id)`).
  - Hooks into generic AMDGPU reset/test infrastructure similarly to 7.0, but with explicit XCP integration.
  - Uses full-instance masks in `hw_init()` and `sdma.sdma_mask` in cleanup/suspend flows.
- Risks:
  - Same visible incompleteness as 7.0 for `inst_rlc_stop()`, `inst_rlc_resume()`, clock/power gating, illegal-inst IRQ processing.
  - `sdma_v7_1_gfx_resume_instance()` calls `sdma_v7_1_inst_ctx_switch_enable(adev, true, i)` and `inst_enable(..., i)` in the SR-IOV path; those helpers expect an instance mask, so passing raw index values is suspicious for nonzero instances.
  - `sdma_v7_1_soft_reset()` builds `inst_mask = GENMASK(NUM_XCC(adev->sdma.sdma_mask) - 1, 0)` and then iterates `for_each_inst`; this appears XCC-count-based rather than instance-count-based and deserves verification against macro semantics.
  - IRQ processing depends on `gfx.funcs->ih_node_to_logical_xcc`; fallback only warns and may misroute fences.
- Study notes:
  - Compare `sdma_v7_1_get_reg_offset()`, `ring_emit_wreg()`, and trap IRQ decoding with 7.0 to see the main architectural delta: XCC-aware addressing and interrupt routing.
  - The VM/PTE packet helpers are a good place to study SDMA 7.1’s changed packet payload shapes: `ring_emit_mem_sync()` now emits 5 payload DWs, and `vm_copy_pte()` omits the extra trailing zero seen in 7.0.
  - `sdma_v7_1_set_ring_funcs()` is the key bridge from physical SDMA instance numbering to logical XCC assignment.
