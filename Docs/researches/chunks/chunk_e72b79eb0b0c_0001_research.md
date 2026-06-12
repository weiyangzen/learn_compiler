# Chunk Research: chunk_e72b79eb0b0c_0001

Source: `sources/linux/drivers/gpu/drm/radeon/cik.c`
Line range: 1-9020

## Scope

This chunk covers most of the Radeon CIK ASIC implementation: firmware declarations and loading, indirect register helpers, golden-register programming, memory-controller and GART setup, graphics/compute command processor bring-up, VM flushes, RLC clock/power gating, interrupt setup and processing, ASIC lifecycle entry points, and the start of DCE8 display formatter/watermark code. The chunk ends in the middle of `dce8_dmif_request_bandwidth()`, so the display watermark path is incomplete here.

## APIs and Entry Points

Externally visible CIK helpers in this range include:

- `cik_get_allowed_info_register()` gates user-visible info-ioctl register reads to a fixed set of status registers.
- `cik_didt_rreg()` / `cik_didt_wreg()` and `cik_pciep_rreg()` / `cik_pciep_wreg()` serialize indirect register access through `didt_idx_lock` and `pciep_idx_lock`.
- `ci_get_temp()` and `kv_get_temp()` read SMC thermal registers and return millidegrees Celsius.
- `cik_get_xclk()` derives the graphics reference clock from SPLL reference frequency and SMC clock-divider state.
- `cik_mm_rdoorbell()` / `cik_mm_wdoorbell()` access the MMIO doorbell aperture with bounds checks against `rdev->doorbell.num_doorbells`.
- `ci_mc_load_microcode()` uploads memory-controller firmware and IO debug registers for dGPU CIK chips.
- Ring and command submission callbacks: `cik_ring_test()`, `cik_fence_gfx_ring_emit()`, `cik_fence_compute_ring_emit()`, `cik_semaphore_ring_emit()`, `cik_copy_cpdma()`, `cik_ring_ib_execute()`, `cik_ib_test()`, `cik_gfx_get_rptr()`, `cik_gfx_get_wptr()`, `cik_gfx_set_wptr()`, `cik_compute_get_rptr()`, `cik_compute_get_wptr()`, and `cik_compute_set_wptr()`.
- Reset and lockup callbacks: `cik_gpu_check_soft_reset()`, `cik_asic_reset()`, and `cik_gfx_is_lockup()`.
- VM/GART callbacks: `cik_pcie_gart_tlb_flush()`, `cik_ib_parse()`, `cik_vm_init()`, `cik_vm_fini()`, and `cik_vm_flush()`.
- RLC/CG/PG helpers exported to sibling code: `cik_enter_rlc_safe_mode()`, `cik_exit_rlc_safe_mode()`, `cik_update_cg()`, `cik_init_cp_pg_table()`, `cik_get_csb_size()`, and `cik_get_csb_buffer()`.
- Interrupt and lifecycle callbacks: `cik_irq_set()`, `cik_irq_process()`, `cik_resume()`, `cik_suspend()`, `cik_init()`, and `cik_fini()`.
- Display entry point `dce8_program_fmt()` plus local DCE8 line-buffer and bandwidth helpers through the start of `dce8_dmif_request_bandwidth()`.

Major static helpers include `cik_init_microcode()`, `cik_init_golden_registers()`, `cik_tiling_mode_table_init()`, `cik_gpu_init()`, `cik_cp_*()` graphics/compute command-processor helpers, `cik_mec_init()` / `cik_mec_fini()`, `cik_gpu_soft_reset()`, `cik_gpu_pci_config_reset()`, `cik_mc_program()`, `cik_mc_init()`, `cik_pcie_gart_enable()` / disable / fini, `cik_rlc_resume()`, `cik_init_cg()` / fini, `cik_init_pg()` / fini, `cik_irq_init()` / disable / suspend / fini / ack, `cik_uvd_*()`, `cik_vce_*()`, and `cik_startup()`.

## Control Flow

The primary initialization path is `cik_init()`. It reads and validates ATOM BIOS, posts the GPU if needed, programs family-specific golden registers, initializes scratch/surface/clocks/fences, queries memory-controller parameters, initializes the BO manager, loads firmware if absent, initializes power management, creates ring descriptors and doorbells, initializes UVD/VCE and the interrupt ring, prepares the PCIe GART, then calls `cik_startup()`.

`cik_startup()` is the main hardware bring-up sequence. It enables PCIe gen3 and ASPM through helpers defined after this chunk, creates the VRAM scratch page, programs MC apertures, optionally loads MC firmware, enables the PCIe GART, initializes GPU tiling/RB/3D state, allocates RLC buffers, initializes writeback and MEC resources, starts fence drivers for GFX/compute/SDMA rings, starts UVD/VCE, initializes and enables the interrupt handler, initializes ring buffers, resumes the graphics and compute CPs, resumes SDMA through `cik_sdma_resume()` in another file, resumes UVD/VCE rings, initializes IB and VM managers, then starts audio.

Suspend and teardown reverse most of that state. `cik_suspend()` stops PM/audio/VM, disables CP and SDMA, suspends UVD/VCE, disables PG/CG, suspends IRQ/RLC, disables writeback and GART. `cik_fini()` fully tears down PM, CP, SDMA, PG/CG, IRQ, RLC, MEC, writeback, VM/IB/IRQ KMS, UVD/VCE, GART, scratch, GEM, fences, BOs, ATOMBIOS, and BIOS memory.

The command processor path is split into graphics and compute. Graphics firmware loading writes PFP, CE, and ME microcode; `cik_cp_gfx_resume()` programs CP ring base, size, read/write pointers, writeback address, starts the ring with clear-state packets from `cik_default_state`, then tests it. Compute firmware loading writes MEC1 and, for Kaveri, MEC2. `cik_mec_init()` allocates HPD/EOP memory; `cik_cp_compute_resume()` initializes per-pipe HPD EOP registers and two kernel queues backed by MQD BOs, programs HQD registers under `srbm_mutex`, enables doorbells, activates queues, and ring-tests them.

The reset flow begins with `cik_gpu_check_soft_reset()`, which samples GRBM/SRBM/SDMA/status registers and returns a reset mask. `cik_asic_reset()` optionally takes a hard PCI config reset immediately, otherwise marks BIOS scratch as engine-hung, performs `cik_gpu_soft_reset()`, rechecks, and may fall back to PCI config reset if `radeon_hard_reset` is enabled. Soft reset disables PG/CG, stops RLC, halts CP/MEC/SDMA, stops MC, writes GRBM/SRBM soft-reset bits, resumes MC, and logs status registers.

The interrupt path uses an IH ring. `cik_irq_init()` allocates it, initializes RLC, programs IH base/control/writeback, disables all sources, enables bus mastering, and turns interrupts on. `cik_irq_set()` materializes software state from `rdev->irq` atomics and arrays into CP, SDMA, CRTC, pflip, and HPD interrupt masks. `cik_irq_process()` acknowledges display status, walks 16-byte IH vectors, dispatches vblank/vline/page-flip/HPD/UVD/VCE/CP/SDMA/thermal/VM-fault events, processes fences, queues hotplug/DP/thermal work, and requests GPU reset on illegal command-stream events.

## State and Data

This chunk defines large static register tables:

- Firmware names via `MODULE_FIRMWARE()` for Bonaire, Hawaii, Kaveri, Kabini, and Mullins, in both legacy uppercase and newer lowercase firmware layouts.
- RLC save/restore register lists for Spectre/Kaveri and Kalindi/Kabini/Mullins.
- Family-specific golden and MGCG/CGCG register sequences for Bonaire, Spectre/Kaveri, Kalindi/Kabini, Hawaii, and Godavari/Mullins.
- Legacy IO MC register tables for Bonaire and Hawaii.

Important mutated `rdev` state includes:

- `rdev->new_fw` and firmware pointers (`pfp_fw`, `me_fw`, `ce_fw`, `mec_fw`, `mec2_fw`, `rlc_fw`, `sdma_fw`, `mc_fw`, `smc_fw`) from `cik_init_microcode()`.
- `rdev->config.cik` geometry, tiling, active CU count, backend mask, tile/macro-tile arrays, and FIFO sizing from `cik_gpu_init()` and tiling/RB helpers.
- `rdev->mc` aperture, VRAM size/width, visible VRAM, GTT placement, and VRAM scratch programming from `cik_mc_init()` and `cik_mc_program()`.
- `rdev->ring[]` descriptors for GFX, CP1, CP2, SDMA0, SDMA1, UVD, and VCE, including ring sizes, read/write pointer offsets, MEC identifiers, queues, doorbells, MQD BOs, and readiness flags.
- `rdev->mec` pipe/queue counts and HPD/EOP BO/GPU address.
- `rdev->rlc` register-list pointers, clear-state data, CP jump-table buffer, save/restore buffer, and PG/CG programming.
- `rdev->gart`, `rdev->vm_manager`, and VM context page-table base state.
- `rdev->ih` ring state, `rdev->irq.stat_regs.cik`, `rdev->pm` vblank/thermal state, and `rdev->needs_reset`.

The chunk also defines `struct hqd_registers`, `struct bonaire_mqd`, `struct kv_reset_save_regs`, and `struct dce8_wm_params` as local hardware-layout or calculation data structures.

## Dependencies

The code depends heavily on Radeon core helpers and hardware macros from included headers: `radeon.h`, `radeon_asic.h`, `cik.h`, `cikd.h`, `evergreen.h`, `si.h`, `vce.h`, `radeon_audio.h`, `radeon_ucode.h`, `clearstate_ci.h`, and `cik_blit_shaders.h`.

Cross-file dependencies visible in this chunk include:

- SDMA implementation from `sources/linux/drivers/gpu/drm/radeon/cik_sdma.c` via `cik_sdma_resume()`, `cik_sdma_enable()`, and `cik_sdma_fini()`.
- UVD/VCE lower-level helpers such as `radeon_uvd_*()`, `uvd_v1_0_*()`, `uvd_v4_2_resume()`, `radeon_vce_*()`, `vce_v1_0_init()`, and `vce_v2_0_resume()` / `vce_v2_0_enable_mgcg()`.
- Evergreen/SI shared helpers for memory-controller stop/resume, display-hung detection, VGA render disable, VRAM/GTT placement, UVD internal clock gating, and RLC reset.
- Radeon memory, fence, IB, VM, IRQ, PM, audio, BIOS, BO, GEM, doorbell, writeback, scratch, and ring infrastructure.
- Linux kernel firmware, PCI, DRM vblank, workqueue, atomics, spinlock, mutex, endian, fixed-point, and delay APIs.

## Risks and Edge Cases

- Firmware loading intentionally rejects mixed old/new firmware sets. A partial new-firmware load sets `new_fw` count but fails if not all required images are validated; error cleanup releases all firmware pointers.
- Several firmware size checks only apply to legacy blobs. New firmware trusts validated headers and offsets, so malformed but validator-passing metadata would affect microcode upload ranges.
- `ci_mc_load_microcode()` returns success even if MC training loops time out; it does not convert a missing `TRAIN_DONE_D0/D1` into an error.
- Doorbell MMIO helpers log out-of-range access and drop/return zero, but callers must still handle silent non-delivery for compute queues.
- Register sequencing is highly order-sensitive: PG/CG disable precedes reset; MC is stopped before aperture/reset changes; SRBM selection is protected by `srbm_mutex`; indirect DIDT/PCIEP accesses use spinlocks.
- `cik_cp_compute_resume()` tests both compute rings but returns 0 even if an individual ring test fails after marking that ring not ready.
- The CP interrupt selection logic maps pipe `3` to `cp_m1p2`/`cp_m2p2`, matching the source but suspicious because pipe-specific registers for pipe 3 exist and are otherwise named `cp_m1p3`/`cp_m2p3`.
- `cik_irq_process()` uses bitwise `&` rather than logical `&&` in CP EOP ring matching; this is probably harmless for boolean comparisons but is easy to misread.
- Reset paths include comments for incomplete engine coverage and compute handling. Illegal CP/SDMA commands set a broad reset request rather than a narrow per-engine recovery.
- Display line-buffer allocation assumes modes above 4096 pixels are too large for one controller but still programs a fallback allocation; combined-controller handling is outside this chunk.
- The chunk ends mid-function at `dce8_dmif_request_bandwidth()`, so display watermark correctness cannot be evaluated from this chunk alone.

## Unresolved Cross-Chunk References

- `cik_pcie_gen3_enable()` and `cik_program_aspm()` are declared and called by `cik_startup()` but defined after this chunk.
- The remainder of `dce8_dmif_request_bandwidth()` and the rest of DCE8 bandwidth/watermark programming continue after line 9020.
- UVD/VCE clock programming (`cik_set_uvd_clocks()`, `cik_set_vce_clocks()`) is outside this chunk.
- ASIC callback table wiring that points external Radeon operations at these functions is not in this chunk and must be checked elsewhere.
- SDMA ring implementation and VM page-table update helpers live in `cik_sdma.c`; this chunk only coordinates SDMA lifecycle and interrupt/fence handling.
- The definitions and exact semantics of many hardware bit macros are in `cikd.h` and related headers, not in this chunk.
