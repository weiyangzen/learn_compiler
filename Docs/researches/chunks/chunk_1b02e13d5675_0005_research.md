# Chunk Research: chunk_1b02e13d5675_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 10062-12400

## Scope

This chunk is a generated-style bitfield macro slice from the AMD GC 10.3.0 shader/mask register header. It contains only C preprocessor constants for register field shifts and masks; it has no functions, structs, enums, inline helpers, or executable statements.

The range starts mid-register with `CB_HW_CONTROL_4__FC_QSB_FIFO_DEPTH_MASK` at line 10062. The matching `CB_HW_CONTROL_4__FC_QSB_FIFO_DEPTH__SHIFT` and the rest of `CB_HW_CONTROL_4` are immediately before this chunk. It then covers color-buffer control, GCEA, SPI probe/throttle, RMI, PMM/GCR, UTCL1, GCVM L2, and GCVM context-control bitfields. The range ends inside `GCVM_CONTEXT15_CNTL` after `WRITE_PROTECTION_FAULT_ENABLE_DEFAULT_MASK`; the `EXECUTE_PROTECTION_FAULT_*` masks and the next `GCVM_CONTEXTS_DISABLE` block are outside this requested range.

## APIs And Data Defined

- The public API surface is the macro naming convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- These macros are consumed by token-pasting helper APIs such as `REG_FIELD_SHIFT(reg, field)`, `REG_FIELD_MASK(reg, field)`, `REG_SET_FIELD(...)`, and `REG_GET_FIELD(...)` from `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h`.
- This chunk defines 2,191 visible `#define` lines: 1,096 shift macros and 1,095 mask macros. The imbalance is caused by chunk boundaries: one `CB_HW_CONTROL_4` mask is included without its preceding shift, while the final `GCVM_CONTEXT15_CNTL` fields include shifts whose final masks continue after line 12400.
- Register names here are field-level companions to the matching GC 10.3.0 offset header, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`.

Major visible register families:

- Color buffer and render-backend controls: `CB_HW_CONTROL_3`, `CB_HW_CONTROL`, `CB_HW_CONTROL_1`, `CB_HW_CONTROL_2`, `CB_DCC_CONFIG`, `CB_HW_MEM_ARBITER_RD`, `CB_HW_MEM_ARBITER_WR`, `CB_RMI_BC_GL2_CACHE_CONTROL`, stutter latency registers, cache eviction points, and RB redundancy/backend-disable fields.
- GCEA and SPI controls: `GCEA_MISC`, latency sampling, DSM control variants, GL2C XBR credits and max burst, probe controls/maps, error status, `GCEA_MISC2`, `SPI_PQEV_CTRL`, `SPI_EXP_THROTTLE_CTRL`, and `GCEA_RRET_MEM_RESERVE`.
- RMI path controls and status: `RMI_GENERAL_CNTL`, `RMI_GENERAL_CNTL1`, `RMI_GENERAL_STATUS`, subblock status registers, xbar config, probe pop logic, UTCL1/XNACK controls, demux, formatter, scoreboard, clock control, CID mapping, spare fields, and RMI redundancy.
- PMM/GCR and UTCL1 controls: `GCR_GENERAL_CNTL`, `GCR_CMD_STATUS`, `GCR_SPARE`, `PMM_GENERAL_CNTL`, PIO control/data, `UTCL1_CTRL`, `UTCL1_ALOG`, invalidation disable, target disable, and `UTCL1_STATUS`.
- GCVM L2 and fault controls: `GCVM_L2_CNTL*`, dummy-page fault fields, invalidation control, protection fault control/status/address/default-address fields, identity aperture and physical-offset fields, MM group real-time class bits, reserved-CID bank selection, parity controls, GCR control, walker throttle fields, and PTE cache dump controls.
- GCVM context controls: repeated `GCVM_CONTEXT0_CNTL` through the visible portion of `GCVM_CONTEXT15_CNTL`, each describing enable, page-table depth/block size, retry behavior, and per-fault interrupt/default handling fields.

## Control Flow

There is no runtime control flow in this header chunk. Control flow is indirect and compile-time:

1. GC 10.3.0 code includes `gc_10_3_0_offset.h` for register addresses and this `gc_10_3_0_sh_mask.h` file for field layout.
2. Driver code calls helper macros such as `REG_SET_FIELD(tmp, GCVM_L2_CNTL, ENABLE_L2_CACHE, 1)`.
3. Token pasting resolves that call to constants such as `GCVM_L2_CNTL__ENABLE_L2_CACHE_MASK` and `GCVM_L2_CNTL__ENABLE_L2_CACHE__SHIFT`.
4. The helper clears and sets the requested bitfield in a 32-bit register value, which later becomes an MMIO write through the matching `mm...` offset macro.

Concrete consumers visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_sdma.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.c`.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants define how consumers pack and unpack hardware register fields in 32-bit values.
- Consumer-side state affected by these definitions includes color-buffer cache/control behavior, DCC/CMASK/FMASK policies, render-backend arbitration, RMI/xbar/scoreboard status and control, UTCL1 translation controls, GCR/PMM control, GCVM L2 cache behavior, GCVM invalidation, fault handling, page-table context enablement, and VM protection fault reporting.
- Read-only/status-style fields such as RMI status, UTCL1 status, GCVM L2 status, and protection fault status are decoded through `_MASK` and `__SHIFT` pairs; write/control fields are encoded through the same pairs.
- Repeated `GCVM_CONTEXTn_CNTL` blocks share an almost identical layout. Consumers can reasonably initialize contexts in loops or copy patterns, but the C preprocessor symbols remain distinct per context number.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h` supplies the matching `mm...` register offsets for the register names whose fields are described here.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h` supplies generated default values for the same ASIC family and is included alongside this header by GC/GFXHUB code.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h` defines the `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD` token-pasting macros that depend on the exact names in this file.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h` and SOC15 register access helpers combine field packing with actual MMIO register reads/writes.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c` is a key semantic consumer for the GCVM fields in this chunk, including L2 setup, context setup, invalidation, and protection fault handling.
- Nearby generated headers for adjacent ASICs, such as `gc_10_1_0_sh_mask.h`, provide similar but not necessarily identical field contracts. They are useful for comparison but are not substitutes for this GC 10.3.0 contract.

## Risks And Invariants

- Exact macro spelling is an ABI-like contract inside the driver source: token-pasting helpers fail at compile time if `REGISTER__FIELD_MASK` or `REGISTER__FIELD__SHIFT` names drift.
- Shift and mask values must match. A wrong shift with a correct mask, or a correct shift with a wrong mask, silently corrupts field packing/unpacking.
- Field widths matter. Multi-bit fields such as `VMID_BYPASS_ENABLE`, `XNACK_FIFO_NUM_USED`, `CLIENT_ID_NO_RETRY_FAULT_INTERRUPT`, `BANK_SELECT`, `GROUP_n_RT_CLASS`, and `PAGE_TABLE_BLOCK_SIZE` must preserve their exact masks or driver-provided values may be truncated or placed into adjacent fields.
- Some field names intentionally contain the word `MASK`, producing macro names like `RMI_GENERAL_CNTL__SKID_FIFO_0_OVERFLOW_ERROR_MASK_MASK`. A cleanup or generator-normalization pass must not treat the doubled suffix as accidental.
- The repeated `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL` layouts should remain consistent unless the hardware spec explicitly changes one context. Copy/paste errors in any one numbered block would compile but misconfigure only that VM context.
- Boundary-local validation will produce false positives unless it accounts for split registers: line 10062 is only the final mask of `CB_HW_CONTROL_4`, and line 12400 is not the end of `GCVM_CONTEXT15_CNTL`.
- These macros are generated hardware facts. Manual edits that look harmless, such as reordering fields, renaming `_CNTLA`/`_CNTLB` variants, or removing sparse bit positions, can break downstream register-table code or diagnostics.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `CB_HW_CONTROL_4`, including the shift definition for `CB_HW_CONTROL_4__FC_QSB_FIFO_DEPTH`.
- The following chunk contains the remainder of `GCVM_CONTEXT15_CNTL`, including the `EXECUTE_PROTECTION_FAULT_ENABLE_INTERRUPT_MASK` and `EXECUTE_PROTECTION_FAULT_ENABLE_DEFAULT_MASK` fields, plus later GCVM context-disable definitions.
- This chunk does not include the file's include guard, license header, closing `#endif`, or surrounding generated-register metadata outside the visible address-block comments.
- Offsets for the visible registers are outside this chunk in `gc_10_3_0_offset.h`; without that file the absolute MMIO targets cannot be resolved.
- Default/reset values are outside this chunk in `gc_10_3_0_default.h`; this range only states field layout, not initial hardware state.
- The actual control sequences that program these fields are outside the chunk, especially in GFXHUB, SDMA, KFD, SMU, and SOC15 support files.
