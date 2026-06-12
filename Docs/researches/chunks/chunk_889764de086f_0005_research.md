# Chunk Research: chunk_889764de086f_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 9920-12292

## Scope

This chunk is a middle slice of the generated AMD GC 11.0.0 shift/mask register header. It defines C preprocessor constants for hardware register bitfield shifts and masks. It has no functions, structs, enums, executable statements, include directives, or include-guard boundary in the requested range.

The requested range starts inside `GCEA_DSM_CNTL2A`: earlier shift definitions for that register are outside the chunk, while the tail shifts and all visible masks are present. It then covers complete register groups through `GCVM_INVALIDATE_ENG9_REQ`, ending just before `GCVM_INVALIDATE_ENG10_REQ`. The visible range contains 2,176 `#define` lines: 1,083 `__SHIFT` constants and 1,093 `_MASK` constants. The mask/shift imbalance is expected because the range starts mid-register.

Visible address-block comments identify generated groups for `gc_gceadec3`, `gc_spipdec2`, `gc_rmi_rmidec`, `gc_pmmdec`, `gc_utcl1dec`, `gc_gcvmsharedpfdec`, `gc_gcvml2pfdec`, `gc_gcvmsharedvcdec`, and `gc_gcvml2vcdec`. The first visible lines continue a preceding GCEA address-decoder block without a fresh address-block marker.

## APIs And Data Defined

The API surface is macro-only. Each bitfield is exposed as constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Driver code normally uses these with register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, and raw mask composition to construct or decode MMIO register values.

Major visible register families:

- `GCEA_*`: address-decoder and GL2C/XBR controls including `GCEA_DSM_CNTL2A`, an empty/comment-only `GCEA_DSM_CNTL2B` marker, `GCEA_GL2C_XBR_CREDITS`, `GCEA_GL2C_XBR_MAXBURST`, `GCEA_PROBE_CNTL`, `GCEA_PROBE_MAP`, `GCEA_ERR_STATUS`, `GCEA_MISC2`, `GCEA_RRET_MEM_RESERVE`, `GCEA_EDC_CNT3`, and `GCEA_SDP_ENABLE`. These define error-injection bits, crossbar credit limits, burst sizing, probe routing, error/fatal interrupt status, request blocking, return-memory reservation, EDC counters, and SDP enablement.
- `gc_spipdec2` `SPI_*`: `SPI_PQEV_CTRL` and `SPI_EXP_THROTTLE_CTRL` expose queue/event and export-throttle controls, including pipe selection and WIF threshold fields.
- `gc_rmi_rmidec` `RMI_*` and `CC_RMI_REDUNDANCY`: RMI general controls/status, subblock status, xbar config, probe pop logic, UTC/XNACK controls, demux behavior, UTCL1 controls/status, formatter controls, scoreboard control/status, xbar arbiter settings, clock controls, RB/GLX CID map, spare registers, and redundancy fields.
- `gc_pmmdec` and `GCR_*`: GCR PIO control/data fields plus PMM control and status masks for mode, disable, command, status, clock, reset, target disable, and spare/status fields.
- `gc_utcl1dec` `UTCL1_*`: L1 translation/cache control, address logging, retry/fault/cache-disable style fields, and visible UTCL1 status fields.
- `gc_gcvmsharedpfdec` `GCMC_*` and `GCUTCL2_*`: top-of-DRAM and aperture address fields, framebuffer offset, system aperture defaults, steering, memory power, cacheable DRAM ranges, local system-memory and local framebuffer ranges, aperture control, UTCL2 clock/busy controls, no-allocate framebuffer controls, harvest bypass groups, and group return fault status.
- `gc_gcvml2pfdec` `GCVM_L2_*`, `GCUTC_*`, and `GCVML2_*`: L2 VM control/status, dummy page fault controls and addresses, invalidation control, protection-fault controls/status/addresses/defaults, identity aperture and physical offset fields, context/control extensions, MM group route classes, reserved CID controls, cache parity controls, clock controls, GCR control, walker throttles, PTE cache dump controls, GPUVA/VMID translation-assist request/response fields, bank select masks, and credit-safety registers.
- `gc_gcvmsharedvcdec` `GCMC_VM_*`: framebuffer location, AGP range/base, system aperture low/high, and L1 TLB control fields for the shared virtual-context decode block.
- `gc_gcvml2vcdec` `GCVM_CONTEXT*`, `GCVM_CONTEXTS_DISABLE`, and `GCVM_INVALIDATE_*`: per-VM context controls for contexts 0 through 15, context-disable masks, invalidate-engine semaphores for engines 0 through 17, and invalidate request fields for engines 0 through 9.

## Control Flow

There is no runtime control flow in this chunk. The constants participate in runtime behavior only after inclusion by C sources that read, write, or update GPU registers.

Typical consumer flow is:

1. A GC 11 source includes `gc/gc_11_0_0_offset.h` and this `gc/gc_11_0_0_sh_mask.h`.
2. The consumer selects a register address from the offset header, often through SOC15 register macros.
3. A helper macro uses token-pasted `__SHIFT` and `_MASK` constants from this header to insert or extract a field.
4. The composed value is written to hardware or decoded from a hardware read.

Important repeated control patterns visible in the data include the 16 `GCVM_CONTEXTn_CNTL` register shapes and the `GCVM_INVALIDATE_ENGn_SEM`/`GCVM_INVALIDATE_ENGn_REQ` engine series. Consumer loops often depend on the matching offset header to provide register spacing while this header provides the identical field layout for each instance.

## State And Data Effects

The chunk itself is immutable compile-time data and performs no reads or writes. Consumers use these constants to affect GPU hardware state in address decoding, GL2/XBR arbitration, probe routing, RMI routing/status, PMM/GCR control, UTCL1 and UTCL2 translation behavior, GCVM L2 cache/page-walk behavior, VM context fault policy, and TLB/cache invalidation.

Several fields define diagnostic interpretation rather than programming policy. Examples include `GCEA_ERR_STATUS`, `GCEA_EDC_CNT3`, `RMI_GENERAL_STATUS`, `RMI_SUBBLOCK_STATUS*`, `RMI_SCOREBOARD_STATUS*`, `PMM_STATUS`, `UTCL1_STATUS`, `GCVM_L2_STATUS`, `GCVM_L2_PROTECTION_FAULT_STATUS`, `GCUTCL2_GROUP_RET_FAULT_STATUS`, PTE cache dump read fields, and GPUVA/VMID translation-assist response fields.

Fault and invalidation state is prominent in this chunk. `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL` expose enable/disable and interrupt/fault behavior for VM contexts, while `GCVM_INVALIDATE_ENG0_REQ` through `GCVM_INVALIDATE_ENG9_REQ` expose per-VMID invalidation request bits, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, protection-fault-status clearing, logging, and 4K-only invalidation.

## Dependencies

- The matching register-offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`; this chunk supplies field positions, not MMIO addresses.
- Related reset/default data lives in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h`.
- Direct GC 11 include users visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc21.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_display.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v11.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v11.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v11.c`, and `sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_plane.c`.
- The macro naming contract depends on register helper definitions outside this chunk. Token-pasting consumers require exact register names, field names, and suffix spelling.
- Adjacent generated GC headers for other ASIC versions share the convention but not necessarily the same values. Similar names in `gc_10_*`, `gc_11_0_3`, or `gc_12_*` headers are not interchangeable without checking the corresponding ASIC generation.

## Risks And Invariants

- Numeric values are hardware ABI data. A wrong shift or mask can silently program the wrong hardware bits while the C code still compiles.
- Each field's `__SHIFT` and `_MASK` must describe the same contiguous bit range. Validation for this chunk must account for the missing early `GCEA_DSM_CNTL2A` shifts before line 9920.
- Macro names are part of the driver API. Renaming or normalizing generated names can break token-pasting helpers and direct mask references.
- Repeated register shapes are intentional. `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL`, invalidate-engine semaphores, and invalidate-engine request registers should remain synchronized unless the hardware specification says otherwise.
- Fault, parity, EDC, invalidation, page-walk, cache, VMID, and protection fields are high-risk. Incorrect definitions can cause stale translations, missed protection faults, spurious interrupts, GPU hangs, bad fault addresses, or misleading diagnostics.
- Reserved, spare, and placeholder fields are still generated API. Their semantics cannot be inferred from this header alone and should not be reused without hardware documentation or generator metadata.
- Some generated names naturally end in doubled suffixes such as `_MASK_MASK` when the logical field name includes `MASK`. That pattern should be treated as deliberate generated output.
- The comment-only `//GCEA_DSM_CNTL2B` marker has no visible field macros in this range. Consumers should not infer absence or presence of hardware solely from the comment without the matching offset/default headers.

## Unresolved Cross-Chunk References

- Lines before 9920 contain the beginning of `GCEA_DSM_CNTL2A`, including the early shift definitions for DRAMRD, DRAMWR, IORD, IOWR, and related page/command/data memory error-injection fields.
- Line 12293 starts `GCVM_INVALIDATE_ENG10_REQ`; later chunks continue the invalidate request series beyond engine 9.
- The actual register offsets, base indices, instance spacing, and reset defaults are in sibling generated headers, not in this chunk.
- Field value enumerations are not present here. Meanings for values such as flush type, page-table depth, cache policy, aperture mode, arbiter mode, throttle mode, VM fault action, and RMI/UTCL1 status encodings require consuming driver code or hardware documentation.
- The generator source for this header is not present in the chunk, so reserved ranges, undocumented gaps, and ASIC-specific differences cannot be independently justified from the visible lines alone.
