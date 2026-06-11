# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v7_0.c

Source group: `group-001358-6e4f3c38ad0d`
Grouped report: `Docs/researches/groups/group-001358-6e4f3c38ad0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v7_0.c`
- Purpose: SDMA 7.0 IP block implementation for AMDGPU. It wires firmware loading, ring setup, IB emission, VM PTE/PDE updates, buffer copy/fill helpers, interrupt handling, reset/recovery, and debug state dumping into the generic `amd_ip_funcs`, `amdgpu_ring_funcs`, `amdgpu_buffer_funcs`, and VM-PTE callback tables.
- Important symbols/config:
  - Firmware declarations: `MODULE_FIRMWARE("amdgpu/sdma_7_0_0.bin")`, `sdma_7_0_1.bin`.
  - Register mapping helpers/constants: `SDMA1_REG_OFFSET`, hypervisor decode window range, `sdma_v7_0_get_reg_offset()`.
  - Core lifecycle: `sdma_v7_0_early_init()`, `sw_init()`, `hw_init()`, `start()`, `hw_fini()`, `soft_reset()`.
  - Ring operations: `sdma_v7_0_ring_funcs`, especially `emit_ib`, `emit_fence`, `emit_mem_sync`, `emit_hdp_flush`, `emit_vm_flush`, `preempt_ib`, `reset`.
  - VM update helpers: `sdma_v7_0_vm_copy_pte()`, `vm_write_pte()`, `vm_set_pte_pde()`, exported through `sdma_v7_0_vm_pte_funcs`.
  - Buffer ops: `sdma_v7_0_emit_copy_buffer()`, `emit_fill_buffer()`, with compression/DCC-related flag handling.
  - MQD setup: `sdma_v7_0_mqd_init()` initializes `struct v12_sdma_mqd`.
- Dependencies:
  - Deeply coupled to AMDGPU core types and helpers: `amdgpu_ring_*`, `amdgpu_ib_*`, `amdgpu_irq_*`, `amdgpu_sdma_*`, `amdgpu_bo_*`, `amdgpu_gmc_emit_flush_gpu_tlb()`, `amdgpu_mes_reset_legacy_queue()`.
  - Hardware-specific register headers: `gc_12_0_0_*`, `hdp_6_0_0_offset.h`, `irqsrcs_gfx_12_0_0.h`, `nbio_v4_3.h`, `v12_structs.h`.
  - MES/user queue integration via `mes_userqueue.h` and `amdgpu_userq_fence.h`.
- Integration role:
  - Exposes `sdma_v7_0_ip_block` and `sdma_v7_0_ip_funcs` for IP discovery/registration.
  - Installs SDMA rings as the memory-manager buffer engine via `adev->mman.buffer_funcs_ring = &adev->sdma.instance[0].ring`.
  - Provides reset/test hooks used by scheduler and GPU recovery paths.
  - Optionally enables user queues when firmware version is high enough and `disable_uq` is false.
- Risks:
  - Several stubs/no-ops: `sdma_v7_0_rlc_stop()`, `sdma_v7_0_ctx_switch_enable()`, `sdma_v7_0_rlc_resume()`, clock/power gating hooks, illegal-inst IRQ handler. Visible functionality is incomplete for compute queues and gating.
  - `sdma_v7_0_wait_for_idle()` hardcodes reads of instances 0 and 1 instead of iterating `num_instances`; that is brittle if topology changes.
  - Microcode load allocates per-instance BOs and can return early on failure; cleanup relies on callers, so partial-init paths merit attention.
  - BE comments indicate possible unverified endianness behavior for pointer shadowing/doorbells.
- Study notes:
  - Good entry points: `sdma_v7_0_start()`, `sdma_v7_0_gfx_resume_instance()`, and `sdma_v7_0_ring_funcs`.
  - The ring packet writers show the SDMA packet ABI directly; use them to understand packet shapes and required alignments.
  - `sdma_reg_list_7_0` plus dump/print helpers show the debug surface the driver expects to inspect after failures.
