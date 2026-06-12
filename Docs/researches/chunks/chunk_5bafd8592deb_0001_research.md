# Chunk Research: chunk_5bafd8592deb_0001

Source path: `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`  
Line range: 1-7601

## Scope and Purpose

This chunk contains almost all of the AMDGPU GFX9 IP implementation up to the start of the ring function table tail. It declares firmware dependencies for Vega10/Vega12/Vega20/Raven/Picasso/Raven2/Arcturus/Renoir/Green Sardine/Aldebaran, defines GFX9 register lists, RAS subblock mappings, golden register tables, KIQ packet helpers, firmware loading, software and hardware init/fini, RLC/CP bring-up, clock and power gating, ring PM4 emission helpers, queue reset, interrupt handling, RAS error counting/injection, and IP dump support.

The chunk is the main implementation behind the `gfx_v9_0` AMD IP block. It wires `struct amd_ip_funcs`, `struct amdgpu_gfx_funcs`, `struct amdgpu_rlc_funcs`, KIQ PM4 callbacks, and the GFX/software-GFX ring function tables that the rest of AMDGPU uses during device init, scheduling, reset, diagnostics, and RAS handling.

## APIs and Entry Points

- IP block lifecycle callbacks are assembled in `gfx_v9_0_ip_funcs`: `early_init`, `late_init`, `sw_init`, `sw_fini`, `hw_init`, `hw_fini`, suspend/resume aliases, idle/wait/soft-reset, clockgating/powergating setters, and IP dump/print callbacks.
- `gfx_v9_0_early_init()` selects GFX function pointers, ring counts, KIQ PM4 callbacks, ring/IRQ/GDS/RLC function tables, RLCG access control, then loads firmware via `gfx_v9_0_init_microcode()`.
- `gfx_v9_0_sw_init()` creates IRQ sources, initializes RLC/MEC BOs, GFX rings, optional MCBP software rings and muxer, compute rings, KIQ, MQDs, early GPU config, RAS, IP dump buffers, and sysfs.
- `gfx_v9_0_hw_init()` loads the cleaner shader, programs golden registers when not SR-IOV VF, initializes constants/TCP config, resumes RLC, resumes CP/KIQ/GFX/KCQ, and applies GFX9.4.2 power-brake setup.
- `gfx_v9_0_late_init()` enables command-stream fault IRQs, runs ECC/RAS workarounds, and initializes debug trap config.
- Ring API callbacks in this chunk include rptr/wptr access, IB emission for GFX and compute, fences, VM flush, pipeline sync, GDS switch, HDP flush, context control, preemption, cleaner shader, register read/write/wait, soft recovery, reset for KGQ/KCQ, and NOP insertion.
- RAS APIs exported through `gfx_v9_0_ras_ops` include `gfx_v9_0_ras_error_inject()`, `gfx_v9_0_query_ras_error_count()`, and `gfx_v9_0_reset_ras_error_count()`.
- KIQ PM4 APIs in `gfx_v9_0_kiq_pm4_funcs` emit SET_RESOURCES, MAP_QUEUES, UNMAP_QUEUES, QUERY_STATUS, INVALIDATE_TLBS, and reset-HW-queue sequences.

## Major Data and State

- Firmware state is stored in `adev->gfx.{pfp_fw,me_fw,ce_fw,rlc_fw,mec_fw,mec2_fw}` and version/feature fields populated through shared microcode helpers.
- GFX configuration state is filled in `adev->gfx.config`, including GB address config fields, tile pipes, banks, RB counts, CU info, FIFO sizes, and backend masks.
- Ring state lives in `adev->gfx.gfx_ring[]`, `adev->gfx.sw_gfx_ring[]`, `adev->gfx.compute_ring[]`, and `adev->gfx.kiq[0].ring`, with doorbell indices, MQD addresses, EOP buffers, scheduler readiness, rptr/wptr writeback addresses, and reset capability masks.
- RLC state includes clear-state data, CSB buffers, CP jump table BOs for APUs, save/restore lists, RLCG register access metadata, safe mode, and RLC firmware control.
- MEC state includes compute queue ownership bitmap, HPD/EOP BO, copied MEC firmware BO, MQD backups, and queue topology (`num_mec`, `num_pipe_per_mec`, `num_queue_per_pipe`).
- Power and clock gating state is controlled through `adev->pg_flags`, `adev->cg_flags`, `adev->pm.pp_feature`, and multiple RLC/CP/PWR registers.
- RAS state uses `ras_gfx_subblocks`, `gfx_v9_0_ras_fields`, EDC counter register tables, UTC/ATC memory-name arrays, and the `ras_err_data` CE/UE counters.
- Diagnostic dump state is allocated in `adev->gfx.ip_dump_core` and `adev->gfx.ip_dump_compute_queues`.

## Control Flow

Initialization begins in `gfx_v9_0_early_init()`, where the driver decides whether the ASIC has graphics rings, computes the number of compute rings, installs function tables, configures RLCG register access, and requests firmware. Firmware selection is version- and platform-sensitive: Picasso AM4 can use `picasso_rlc_am4.bin`, Raven kicker can use `raven_kicker_rlc.bin`, Aldebaran SR-IOV VF can use SJT MEC firmware, and some IP versions skip separate MEC2 firmware. Firmware versions also decide whether direct wait-reg-mem register-write waits are safe.

Software initialization then builds the host-side objects. It sets MEC topology, optionally enables the cleaner shader based on firmware versions, registers CP IRQ sources, initializes RLC and MEC BOs, creates the physical GFX ring when present, creates software GFX rings and the ring muxer for MCBP, walks enabled MEC queues to create compute rings, initializes KIQ and MQD storage, computes early GPU configuration, registers RAS, allocates IP dump buffers, and exposes sysfs.

Hardware initialization programs golden registers and constants, initializes VMID SH_MEM/GDS state, sets RB/CU info, resumes RLC, and resumes CP. RLC resume stops RLC, disables clock gating, initializes CSB/save-restore/power-gating state, optionally uploads RLC firmware for legacy loading, handles LBPW per IP version, sets SPM VMID, and restarts RLC. CP resume optionally uploads PFP/CE/ME/MEC firmware, disables engines, initializes KIQ, configures and starts GFX RB0 when present, maps compute queues through KIQ, tests rings, and enables GUI idle interrupts.

Submission-time control flows through ring callbacks. GFX IB emission chooses CE or DE packet type, handles preemption metadata and GDS backup state, writes IB address/control, and lets shared helpers update emit accounting. Compute IB emission can first reset GDS max wave ID, then emits a compute indirect buffer packet. Fences use RELEASE_MEM for regular rings and WRITE_DATA/CPC interrupt status for KIQ. Pipeline sync emits partial flush events plus ACQUIRE_MEM. VM flush delegates GPU TLB flush to GMC and syncs PFP to ME for graphics.

Reset and recovery paths split by ring type. `gfx_v9_0_reset_kgq()` issues CP_VMID_RESET through KIQ, emits/waits for trail fences, clears the reset register, restores legacy pipeline state, and ends the reset helper. `gfx_v9_0_reset_kcq()` unmaps the queue through KIQ, waits under RLC safe mode for HQD inactive, restores MQD/ring state, remaps the queue, and ends reset. `gfx_v9_0_soft_reset()` derives GRBM soft-reset bits from busy status, stops RLC/CP parsing, toggles GRBM_SOFT_RESET, and delays for settle.

Shutdown disables IRQs, disables KCQ unless RAS interrupt recovery is active, handles SR-IOV special polling shutdown, optionally deinitializes KIQ registers, disables CP, and stops RLC unless an A+A reset or newer GFX9.4.2+ RLC-control condition says to skip it.

## Dependencies and Integration Points

- Register access depends on SOC15 macros, generated GC/PWR offsets and masks, RLC shadow/no-KIQ variants, doorbell writes, and GRBM/SRBM selection locks.
- Firmware and microcode parsing use `amdgpu_ucode_request()`, `amdgpu_gfx_cp_init_microcode()`, `amdgpu_gfx_rlc_init_microcode()`, PSP firmware load mode checks, and firmware header structures.
- Ring and scheduling integration depends on `amdgpu_ring_*`, `amdgpu_ib_*`, `dma_fence`, `drm_sched_fault()`, KIQ helpers, MQD allocation, and the ring muxer for software GFX rings.
- Memory management depends on reserved kernel BO creation/freeing for MEC HPD/EOP, MEC firmware copy, RLC clear-state, RLC CP table, MQDs, writeback slots, and CSA metadata.
- Platform behavior is gated by `amdgpu_ip_version()`, `adev->flags & AMD_IS_APU`, `adev->apu_flags`, `adev->asic_type`, SR-IOV checks, reset/suspend flags, PM firmware version, and GFXOFF quirks keyed by PCI IDs.
- Power/clock gating depends on RLC safe mode, `amdgpu_gfx_off_ctrl*()`, SMU/PWR registers, RLC save-restore support, `amdgpu_lbpw`, and RLC/CP firmware capability.
- RAS depends on AMDGPU RAS block registration, PSP TA RAS injection, `amdgpu_ras_is_supported()`, SOC15 RAS field helpers, indexed UTC/ATC EDC registers, and optional GFX9.4/GFX9.4.2 external RAS implementations.
- GFX9.4.2 and GFX9.4 helpers are referenced for golden registers, SQ/debug trap config, RAS, EDC GPR workarounds, and power brake behavior.

## Version-Specific Behavior

- IP versions 9.4.1 and 9.4.2 set `num_gfx_rings` to zero, so paths that require graphics rings are skipped or guarded.
- Golden register programming differs for Vega10, Vega12, Vega20, Raven/Raven2/Picasso, Renoir, Arcturus, and GFX9.4.2.
- GB address config is hardcoded for several families but read/masked from hardware for Vega20/Arcturus/Renoir/GFX9.4.2, with Atom firmware fallback for some.
- GFXOFF is disabled by PCI quirk list and by RLC firmware capability checks on Raven/Picasso-like APUs; supported APU paths set GFX PG/CP/RLC SMU handshake flags.
- Cleaner shader support is firmware-version gated and uses a different packet opcode on GFX9.4.2.
- KIQ doorbell range can be enlarged for GFX9.3.0 with sufficiently new firmware.
- GFX9.3.0 reads a SMUIO golden TSC counter directly for GPU clock; older/default paths use RLC capture or KIQ under SR-IOV runtime.

## Risks and Edge Cases

- Many register writes assume correct GRBM/SRBM selection and safe-mode sequencing; missing unlock/reset selection would affect all following register accesses.
- Several helpers contain `BUG_ON()` for alignment, unexpected register-list structure, or unsupported non-doorbell compute rings, so malformed inputs can hard-stop the kernel rather than return errors.
- Firmware version gates are critical. Older firmware disables optimized write-wait paths and may disable GFXOFF; incorrect version detection can produce hangs or power-management instability.
- `gfx_v9_0_kiq_read_clock()` allocates a writeback slot and has a subtle cleanup risk because slot index zero is only freed on the success path or when `reg_val_offs` is nonzero in the failure path.
- `gfx_v9_0_get_clockgating_state()` sets `*flags = 0` for SR-IOV VF but does not return immediately before reading registers in this chunk.
- RAS reset/query walks large SE/instance tables with GRBM selection; table size comments warn that register arrays and expected sizes must stay synchronized with workaround logic.
- `gfx_v9_0_ring_insert_nop()` emits a header packet plus generic NOP insertion; off-by-one assumptions are embedded in comments and frame-size budgeting.
- `gfx_v9_0_do_edc_gpr_workarounds()` computes IB sizes manually from register array sizes and shader blobs. A mismatch between arrays, `gpr_reg_size`, and shader requirements can overflow or underprogram the IB.
- Some compute-ring tests in CP resume call `amdgpu_ring_test_helper(ring)` without propagating failure, so compute test errors may be logged but not abort init.
- IP dump skips entirely if no GFX rings exist, even though compute queues may exist on compute-only ASICs.

## Unresolved Cross-Chunk References

- The requested range ends at line 7601 inside the ring function table region. The rest of `gfx_v9_0_ring_funcs_compute`, KIQ ring functions, `gfx_v9_0_set_ring_funcs()`, IRQ function tables, GDS init, CU bitmap helpers, and the exported `gfx_v9_0_ip_block` continue after this chunk.
- `gfx_v9_0_set_irq_funcs()`, `gfx_v9_0_set_gds_init()`, and `gfx_v9_0_set_ring_funcs()` are only forward-declared and referenced in this chunk; their concrete assignments are outside the line range.
- External helpers and tables from `gfx_v9_4.c`, `gfx_v9_4_2.c`, `clearstate_gfx9.h`, `gfx_v9_0_cleaner_shader.h`, core AMDGPU ring/GFX/RAS/GMC/NBIO/PSP code, and generated register headers are required to fully validate behavior.
- The final compute/KIQ ring function table sizes and callbacks cannot be completely described from this chunk because the compute table continues beyond line 7601.
