# Chunk Research: chunk_b3383735c729_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

Line range: 40033-42388

## Scope and Role

This chunk is part of an auto-generated AMD GC 12.1.0 register shift/mask header. It exports preprocessor constants only: each register field is represented by a `__SHIFT` macro and a corresponding `_MASK` macro. There are no C functions, types, storage definitions, inline helpers, or executable control flow in this range.

The visible register definitions cover several graphics core address blocks:

- The tail of the previous power/clock-gating area, beginning inside `GFX_ICG_TCP_CTRL`.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_sc_pwrdec`, with scan-converter clock gating controls.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_gl1_pwrdec`, with GL1 clock and MGCG override controls.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_hypdec`, with GL1 pipe steering, shader-array/user, RMI redundancy, and shader-rate fields.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_grbmh_hypdec`, with WGP/RB remap controls.
- `CHIP_XCD_gfxip_aigc_gcutcl2_inst0_gcvmsharedpfdec`, `gcvml2pfdec`, and `gcl2tlbpfdec`, with GC VM shared, L2, page-fault, TLB, credit, and translation-assist fields.
- `CHIP_XCD_gfxip_aigc_gcutcl2_inst0_gcvmsharedvcdec` and `gcvml2vcdec`, with framebuffer/system aperture, per-context VM controls, context-disable controls, and invalidation semaphore/request fields.

## API Surface

The public API is the macro namespace included by AMDGPU driver code that reads or writes memory-mapped GC registers. The macros are intended to be paired with register-address macros from neighboring generated headers, typically by callers using read-modify-write helpers or bitfield construction helpers.

Important macro families in this chunk include:

- Clock-gating and power gating controls:
  - `GFX_ICG_TCP_CTRL`, `GFX_ICG_TCP_CTRL2`, `ICG_LDS_CLK_CTRL`, `GFX_ICG_UTCL1_CTRL`, `GFX_ICG_GRBMH_CTRL`.
  - `CGTT_SC_CLK_CTRL0` through `CGTT_SC_CLK_CTRL4`.
  - `ICG_GL1C_CLK_CTRL`, `ICG_GL1XC_CLK_CTRL`, `ICG_GL1A_CTRL`, `ICG_GL1XA_CTRL`.
  - `GL1I_GL1R_MGCG_OVERRIDE` and `GL1XI_GL1XR_MGCG_OVERRIDE`.
- GL1 and shader-array topology controls:
  - `GL1_PIPE_STEER_LSB`, `GL1_PIPE_STEER_MSB`, and `GL1_HASH_CFG`.
  - `GC_USER_SHADER_ARRAY_CONFIG`, `GC_USER_RB_BACKEND_DISABLE`, `GC_USER_RMI_REDUNDANCY`, and `GC_USER_SHADER_RATE_CONFIG_1`.
- GRBMH remapping:
  - `GRBMH_WGP_SA0_REMAP_CNTL`, `GRBMH_WGP_SA1_REMAP_CNTL`.
  - `GRBMH_RB_SA0_REMAP_CNTL`, `GRBMH_RB_SA1_REMAP_CNTL`.
- GC VM shared and L2 control/status:
  - `GCMC_VM_SYSTEM_APERTURE_DEFAULT_ADDR_*`, `GCMC_SHARED_ACTIVE_FCN_ID`, `GCUTCL2_ICG_CTRL`, `GCUTCL2_CGTT_BUSY_CTRL`, and `GCUTCL2_GROUP_RET_FAULT_STATUS`.
  - `GCVM_L2_CNTL`, `GCVM_L2_CNTL2`, `GCVM_L2_CNTL3`, `GCVM_L2_CNTL4`, `GCVM_L2_CNTL5`, `GCVM_L2_STATUS`, `GCVM_L2_ICG_CTRL`, and `GCVM_L2_GCR_CNTL`.
  - `GCVM_L2_MM_GROUP_RT_CLASSES`, bank-select reserved-client fields, cache-parity controls, PTE cache dump controls, and walker throttle controls.
- Fault and debug fields:
  - `GCVM_DUMMY_PAGE_FAULT_*`.
  - `GCVM_L2_PROTECTION_FAULT_CNTL_*`, `GCVM_L2_PROTECTION_FAULT_STATUS_*`, `GCVM_L2_PROTECTION_FAULT_ADDR_*`, and default fault-address fields.
  - `GCVM_DEBUG`, `GCVML2_MAIN_DEBUG`, and `GCVML2_WALKER_DEBUG`.
- GPUVA VMID translation assist:
  - `GCUTC_GPUVA_VMID_TRANSLATION_ASSIST_REQUEST_ADDR_*`, `REQUEST_ATTR`, `RESPONSE_ADDR_*`, and `RESPONSE_ATTR`.
- Credit safety and interrupt-related controls:
  - `GCUTCL2_CREDIT_SAFETY_*`, `GCVML2_CREDIT_SAFETY_IH_FAULT_INTERRUPT`, `GCVML2_WALKER_CREDIT_SAFETY_FETCH_RDREQ`, `GCVM_L2_UTCL2_FED_*`, and `GCVML2_IH_FAULT_INTERRUPT_CNTL`.
- TLB controls:
  - `GC_L2TLB_TLB0_STATUS` and `GC_L2TLB_TLB0_RETRY_CNTL`.
- VM aperture and context controls:
  - `GCMC_VM_FB_LOCATION_*`, `GCMC_VM_AGP_*`, `GCMC_VM_SYSTEM_APERTURE_*`, and `GCMC_VM_MX_L1_TLB_CNTL`.
  - `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL`, each with the same field layout for context enablement, page-table depth/block size, retry policy, and per-fault interrupt/default behavior.
  - `GCVM_CONTEXTS_DISABLE`, covering per-context disable bits and preserve flags.
- VM invalidation controls:
  - `GCVM_INVALIDATE_ENG0_SEM` through `GCVM_INVALIDATE_ENG17_SEM`.
  - `GCVM_INVALIDATE_ENG0_REQ` through the visible part of `GCVM_INVALIDATE_ENG12_REQ`.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is declarative: address-block comments group related register field constants, and each register comment is followed by its field shifts and masks.

Consumer control flow exists outside this file. Typical users will select a register address from a sibling `*_d.h` or offset header, then use these constants to compose a register value or extract fields. For example, GC VM initialization paths may use `GCVM_CONTEXT*_CNTL` masks to enable VM contexts and set fault behavior, while TLB invalidation paths may use `GCVM_INVALIDATE_ENG*_REQ` and `GCVM_INVALIDATE_ENG*_SEM` fields as part of a request/acknowledgement sequence.

## State Represented

Although the file itself holds no state, the constants describe hardware state in several sensitive areas:

- Clock-gating override state for texture cache, LDS, UTCL1, GRBMH, scan converter, and GL1 blocks. Setting override bits can force clocks on/off or alter dynamic/static clock behavior, affecting power and liveness.
- GL1 pipe steering and hash state, which can influence how work, channels, or cache traffic is distributed.
- Harvesting, remap, and redundancy state for WGPs, shader arrays, render backends, and RMI lanes. These fields likely reflect SKU configuration, repaired units, or topology remapping.
- GC VM aperture state for framebuffer, AGP, and system address ranges.
- Per-VM-context translation state for contexts 0-15, including page-table depth, block size, context enablement, retry policy, and fault handling.
- GCVM L2 cache/TLB state, including cache controls, bank selection, parity checking/injection, GCR client settings, PTE dump controls, walker throttling, and outstanding/credit-safety settings.
- Fault capture and reporting state, including dummy-page faults, protection-fault status, faulting addresses, default physical addresses, VMID/VFID/client IDs, and poison/fault interrupt controls.
- VM invalidation request/semaphore state across multiple invalidation engines.

## Dependencies and Integration Points

This header depends only on the C preprocessor. It is meant to be included by other AMDGPU sources, not compiled independently.

External integration points are implicit:

- Register address definitions for the same ASIC/register block live outside this chunk, likely in sibling generated address headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/`.
- AMDGPU register helpers such as read/write, field-update, and mask/shift helpers consume these macros. This chunk does not define those helpers.
- Firmware, bring-up scripts, and driver code must agree with the hardware register specification that generated this file. The values here are contract data, not computed behavior.
- The repeated VM-context and invalidate-engine layouts imply external loops or tables may index contexts/engines elsewhere, but this header only exposes flattened macro names.

## Risks and Edge Cases

- The chunk starts in the middle of `GFX_ICG_TCP_CTRL`; `SOFT_OVERRIDE_0` through at least `SOFT_OVERRIDE_2` shifts and the register comment are outside this line range. The visible `GFX_ICG_TCP_CTRL` macro set is incomplete unless merged with the previous chunk.
- The chunk ends in the middle of `GCVM_INVALIDATE_ENG12_REQ`; several mask definitions for that register and later invalidate request engines are outside this range. The visible `GCVM_INVALIDATE_ENG12_REQ` macro set is incomplete unless merged with the next chunk.
- Since this is generated hardware contract data, a one-bit shift or mask error can silently corrupt register programming. Risk is highest around multi-bit fields such as VMID/VFID/client IDs, page-table depth, remap targets, address high bits, and invalidate request masks.
- Many register families are repetitive. Manual edits are error-prone because a copy/paste mismatch between a field name, shift, and mask may compile cleanly but program the wrong hardware bit.
- Several fields are control/status handshake fields (`READY`, `REQ`, `ACK`, invalidate semaphores, status bits). Callers must know which bits are write-one, read-only, sticky, or self-clearing from the hardware spec; this header does not encode access semantics.
- Address fields are split into low/high registers with different widths, such as 32-bit low parts and 8- or 13-bit high parts. Consumers must combine them with the correct page/address granularity.
- Per-context fault-policy macros are duplicated for contexts 0-15. Code that updates a single context by string-like macro selection cannot derive the macro names dynamically in C; it needs explicit switch/table logic or generated call sites.
- The `GCVM_INVALIDATE_ENG*_REQ` macros repeat the same layout across engines, but this chunk only reaches engine 12. Whole-file analysis is needed to confirm the count and whether engines 13-17 also have request registers matching the semaphore count.

## Unresolved Cross-Chunk References

- Previous chunk: contains the beginning of the `GFX_ICG_TCP_CTRL` register definition and the preceding `CGTT_PH_CLK_CTRL3` family. Merge must reconstruct the full `GFX_ICG_TCP_CTRL` shift/mask set.
- Next chunk: should continue `GCVM_INVALIDATE_ENG12_REQ` and likely define additional `GCVM_INVALIDATE_ENG13_REQ` through higher engines plus subsequent register blocks. Merge must verify invalidation engine request coverage against the semaphore definitions visible here.
- Whole-file context is needed to identify include guards, generated-header provenance comments, and any naming aliases or duplicated fields outside this chunk.
- Consumer code is outside this chunk; the report cannot confirm which of these macros are actively used by AMDGPU initialization, fault handling, VM invalidation, power management, or debug paths.
