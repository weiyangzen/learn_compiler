# Chunk Research: chunk_0946d6fdcf3a_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 17749-20304

## Scope

This chunk is a middle slice of the generated AMD GC 12.1.0 register shift/mask header. It contains only preprocessor constants for hardware register bitfields: `__SHIFT` macros for least-significant bit positions and `_MASK` macros for packed field masks. There are no C functions, structs, enums, includes, executable statements, or local storage in this range.

The range starts inside the `RLC_SPM_ACCUM_STATUS` field table, after the earlier status-field shift definitions, and ends inside `RLC_GFX_IH_CLIENT_SE_STAT_H`, before the `SE7_*` masks and the following SDMA interrupt-handler status table. Both ends are cross-chunk continuations.

Visible address-block transitions split the chunk into generated register groups for:

- RLC SPM accumulator, SPM/RSPM request/return, perfmon, and SPM status fields.
- GCR and CHA performance-counter select fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_gdfll_xvmin_xvmin_xvmin_reg_blk`: `XVMIN_XVMIN_WR_DATA`.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_hypdec`: RLC GPU IOV, SDMA, scheduler, hypervisor semaphore, GPM/LX6/SRM memory windows, GTS offsets, hash/pipe steering, and user-disable fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_cphypdec`: CP hypervisor, PFP/ME/MEC/MES microcode, instruction-cache, data-cache, base, bound, checksum, and version fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_grbm_hypdec`: GRBM indexed access and SE/SA remap controls.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_rlcdec`: RLC control, timers, interrupts, clock gating, power gating, doorbells, SERDES, SRM, UTCL1, SPP profiling, residency counters, and GFX IH client fields.

## APIs And Data Defined

The visible API is the macro namespace exported by this generated header. In this line range there are 2,134 `#define` lines: 1,063 `__SHIFT` definitions and 1,091 `_MASK` definitions, with many `RESERVED` fields preserved as named hardware bit ranges.

Each field normally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the unshifted 32-bit register mask.

Major visible register families include:

- `RLC_SPM_ACCUM_*`, `RLC_SPM_*`, and `RLC_PERF*`: accumulator control/status/mode, sample thresholds, data RAM count/regions, SPM pause/status, clock counters, trigger values, global user data, RSPM request/return op/data fields, command acknowledge states, and low-level RLC perfmon selectors.
- `GCR_PERFCOUNTER*` and `CHA_PERFCOUNTER*`: performance counter select/control fields with `PERF_SEL`, `CNTR_MODE`, instance, clear, increment, and enable-style fields.
- RLC GPU IOV and virtualization support: `RLC_GPU_IOV_VF_ENABLE`, `RLC_GPU_IOV_CFG_REG*`, SDMA status/busy status, VF doorbell status/set/clear, VF masks, scheduler registers, active function ID, VM busy status, SMU/RLC responses, virtual reset request, and hypervisor semaphores.
- RLC firmware and internal memory access windows: `RLC_GPM_UCODE_*`, `RLC_GPM_IRAM_*`, `RLC_LX6_DRAM_*`, `RLC_LX6_IRAM_*`, `RLC_GPM_SCRATCH_*`, `RLC_SRM_DRAM_*`, and `RLC_SRM_ARAM_*`.
- CP hypervisor and microcode fields: context range base/end, PFP/ME/MEC microcode address/data windows, RAM read/write address windows, checksums, instruction-cache base/control/op-control fields, MES instruction/data base and bounds, and RS64/MEC base/bound fields.
- GRBM and topology controls: `GRBM_GFX_INDEX_SR_*`, `GRBM_GFX_CNTL_SR_*`, `GC_IH_COOKIE_0_PTR*`, `GRBM_SE_REMAP_CNTL`, `GRBM_SA_REMAP_CNTL`, `GLARB_*`, `CH_*`, and user SA/HBM disable fields.
- RLC core state: `RLC_CNTL`, `RLC_STAT`, active mask, SE status, refclock timestamps, GPM timers, legacy and main interrupt status/clear, MGCG controls, MCA interrupt controls, clock count controls/status, RLCG/RLCV doorbell controls/status/data/ranges, and GPU clock count capture fields.
- RLC power, clock, and low-power controls: `RLC_PG_CNTL`, `RLC_CGTT_MGCG_OVERRIDE`, `RLC_CGCG_CGLS_CTRL*`, `RLC_CGCG_RAMP_CTRL`, dynamic/static power-gating status and requests, always-on WGP masks, max WGP count, auto power-gating control, and residency counters.
- RLC data-path/debug helpers: SERDES read/mask/control/data/busy fields, GPM general registers, GPR registers, SRM command/status/indexed access, UTCL1 control/status/error fields for LX6/SPM/GPM/SRM/DMA/DLG, R2I controls, and spare interrupt fields.
- Shader profiling and private status: `RLC_SPP_CTRL`, `RLC_SPP_SHADER_PROFILE_EN`, `RLC_SPP_SSF_*`, inflight read address/data, profile info, global shader ID and valid bits, SPP status, private status levels, stall-state update, PBB info, and reset fields.
- Residency and interrupt-handler client fields: power/clock/deep-sleep/ULV/PCC/general residency counter control, event counters, ref counters, `RLC_GFX_IH_CLIENT_CTRL`, arbiter status, and low/high SE client status through `SE6_RESERVED_MASK`.

## Control Flow

There is no direct runtime control flow in this chunk. The constants become compile-time inputs to AMD GPU register access paths.

Typical consumer flow is:

1. GC 12.1.0 implementation code includes this header with the matching offset header.
2. Driver code or helper macros refer to symbolic field names directly, through `REG_SET_FIELD`/`REG_GET_FIELD`, raw `*_MASK` checks, or shifts while building MMIO values.
3. The compiled field constants determine which bits are read, cleared, set, waited on, or decoded in memory-mapped GC registers.
4. Runtime behavior occurs in the including amdgpu/amdkfd code, not in this generated header.

Because the header is field-layout data, control-flow risk is indirect: a wrong field constant compiles cleanly but can make consumer code poll the wrong status bit, enable the wrong RLC/CP mode, clobber adjacent reserved bits, or acknowledge the wrong interrupt/error condition.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its state effects are hardware-facing through consumers:

- RLC SPM fields affect performance-monitor accumulation, sample requests, SPP/SPM/SWA modes, rearm/start/reset strobes, SPM pause state, clock counters, and RSPM request/response status.
- GPU IOV fields affect VF enablement, scheduler state, active function IDs, VF doorbell state, SDMA busy/status reporting, virtual reset signaling, and SMU/RLC command responses.
- GPM/LX6/SRM memory window fields select firmware, scratch, DRAM, ARAM, IRAM, and microcode address/data registers used by RLC firmware loading or diagnostics.
- CP microcode and cache fields affect hypervisor-visible PFP/ME/MEC/MES firmware upload, checksum/version reporting, instruction-cache base/control, data-cache base, and bound programming.
- GRBM/GLARB/CH fields affect graphics index/control shadow-register access, SE/SA remapping, pipe steering, hash configuration, local cache behavior, AID selection, and user-disabled SA/HBM state.
- RLC core fields affect enablement, status decode, thread timers, interrupt reporting/clearing, clock gating, power gating, GPU clock count capture, doorbell setup/status, SERDES indexed access, and UTCL1 error/status reporting.
- SPP and IH-client fields expose shader profiling control/status and graphics interrupt-handler client buffering, protocol-error, overflow, mask, clear, arbiter, and halt controls.
- Residency counter fields expose reset/enable/ack/overflow controls and raw event/reference counters for power, clock, deep-sleep, ULV, PCC, and general residency domains.

## Dependencies

- The file-level include guard `_gc_12_1_0_SH_MASK_HEADER` is opened near the top of the source file and closed after later chunks.
- The companion offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h` supplies register addresses and base-index macros. This chunk only supplies field layouts.
- In-tree include sites for this GC 12.1.0 mask header include:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/soc_v1_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v7_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v12_1.c`
- Consumers commonly use AMD register helper conventions such as `REG_SET_FIELD`, `REG_GET_FIELD`, direct `*_MASK` tests/updates, and `1 << *__SHIFT` expressions.
- Hardware meaning depends on the ASIC register database that generated the header. The generator and the register database are not visible in this chunk.

## Risks And Invariants

- Generated-register fidelity is the main invariant. Manual edits to any shift or mask can silently corrupt MMIO packing.
- Shift/mask pairs must stay consistent. For a single-bit field, the mask should equal `1 << shift`; for wider fields, the mask should cover the full intended bit range at that shift. Dense packed fields such as GRBM remap controls, doorbell controls, timer controls, and IH client status fields are especially sensitive.
- `RLC_SPM_ACCUM_CTRL__StrobeStartSpm__SHIFT` is `0x4` while `RLC_SPM_ACCUM_CTRL__StrobeStartSpm_MASK` is `0x000000F0L`, so consumers must treat it as a 4-bit field, not a single-bit strobe.
- Reserved fields are still part of the generated ABI. Consumers should avoid writing nonzero values unless hardware documentation explicitly requires it, and regeneration should preserve reserved masks to avoid accidentally shifting adjacent named fields.
- Status, clear, ack, overflow, and busy fields are mixed with ordinary control fields. Examples include `RLC_GPM_TIMER_STAT`, `RLC_GPM_LEGACY_INT_CLEAR`, MCA interrupt controls/info, doorbell hit/status fields, residency `*_ACK`/`COUNTER_OVERFLOW`, and IH client protocol/overflow/error-clear bits. Misclassifying these can lose events or produce ineffective polling.
- Multi-instance families must remain aligned: SDMA0-7 status pairs, SE0-7 IH client status fields, GPM timer 0-4 bits, doorbell 0-3 data registers, CP PFP/ME/MEC/MES mirrored base/control fields, and residency domains follow repeated layouts where copy/paste or token substitution errors may still compile.
- Virtualization and hypervisor-visible fields are high blast-radius constants. Incorrect IOV, VF, scheduler, virtual reset, CP hypervisor microcode, or RLC response masks could affect SR-IOV isolation, scheduling, or firmware handoff behavior.
- Numeric constants use a trailing `L`; formatting or generator changes should preserve integer-width expectations for Linux C preprocessor expressions.

## Unresolved Cross-Chunk References

- Lines before 17749 contain the start of the file, the include guard, earlier GC register families, and the beginning of `RLC_SPM_ACCUM_STATUS`, including shifts for `NumbSamplesCompleted` through `SwaAccumArmed`.
- Lines after 20304 contain the remaining `RLC_GFX_IH_CLIENT_SE_STAT_H` masks for `SE7_*`, the following `RLC_GFX_IH_CLIENT_SDMA_STAT` and other IH/SPM mask tables, later GC 12.1.0 register families, and the final `#endif`.
- The matching register offset macros are outside this chunk, so absolute MMIO addresses and base-index pairing cannot be derived from this slice alone.
- The runtime code paths that include and consume these field macros are outside the chunk. Field intent here is inferred from generated names, repeated layout patterns, and local address-block comments.
- The authoritative generated-register source is not visible, so this report cannot validate hardware intent for field widths, reserved gaps, write-one-to-clear behavior, or status-vs-control semantics beyond the local macro names.
