# Chunk Research: chunk_b07d902c4a16_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 44061-46370

## Scope

This chunk is a generated AMD NBIO 7.7.0 shift/mask header slice. It contains preprocessor constants only: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros, plus generated `//REGISTER` and `// addressBlock` comments. There are no functions, structs, enums, storage objects, include directives, preprocessor conditionals, or executable statements in this range.

The requested range contains 2,192 `#define` macros and 116 generated comments. It begins in the middle of `SMN_MST_EP_CNTL5`, with trailing shift and mask definitions for `SMN_ERRRSP_DATA_ALLF_DIS_EP_DEV*_*` fields. It then covers BIF self-ring interrupt/vector controls, NBIF strap/pending/power-break controls, GMI weighted-round-robin and pool-credit fields, atomic/PASID/DMA/BME error logging, endpoint urgent/pending masks, virtual-wire change/reset/trigger controls, NBIF clock-gating/deepsleep controls, SMN master controls, SDP virtual-wire controls, reset controller registers, function-level-reset and D3hot-to-D0 reset controls, interrupt status/mask registers, and D-state value registers. It ends at the comment for `DEV1_PF0_D3HOTD0_RST_CTRL`; that register's field macros are outside the requested range.

## APIs And Data Defined

The public API surface is the generated register bitfield namespace consumed by AMDGPU register helpers. For each field, `__SHIFT` gives the bit offset and `_MASK` gives the already-positioned mask. Callers normally use these via token-pasting helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `REG_FIELD_SHIFT`, and `REG_FIELD_MASK`, combined with matching register offsets from `nbio_7_7_0_offset.h`.

Major visible macro groups:

- `SMN_MST_EP_CNTL5`: trailing per-device/per-PF masks for disabling all-ones SMN error-response data on endpoint devices 0-2 and PFs 0-7.
- Self-ring and interrupt selection controls: `BIF_SELFRING_BUFFER_VID`, `BIF_SELFRING_VECTOR_CNTL`, `NBIF_INTX_DSTATE_MISC_CNTL`, `EP*_INTR_URGENT_CAP`, and `EP_PEND_BLOCK_MSK`.
- Miscellaneous NBIF policy controls: `NBIF_STRAP_WRITE_CTRL`, `NBIF_PENDING_MISC_CNTL`, `NBIF_PWRBRK_REQUEST`, `NBIF_MGCG_CTRL_LCLK`, and `NBIF_DS_CTRL_LCLK`.
- GMI arbitration and credits: `BIF_GMI_WRR_WEIGHT`, `BIF_GMI_WRR_WEIGHT2`, `BIF_GMI_WRR_WEIGHT3`, `BIFC_*_POOLCRED_ALLOC`, and performance counter high-half registers.
- Error logs and clear bits: `BIF_ATOMIC_ERR_LOG_DEV0_F0` through `DEV2_F6`, `BIF_DMA_MP4_ERR_LOG`, `BIF_PASID_ERR_LOG`, `BIF_PASID_ERR_CLR`, and `BIFC_BME_ERR_LOG_HB`.
- Virtual-wire controls: low and high `NBIF_SMN_VWR_VCHG_*`, `NBIF_SMN_VWR_WTRIG_CNTL*`, `NBIF_SMN_VWR_VCHG_DIS_CTRL_1*`, and `NBIF_SDP_VWR_VCHG_*` groups.
- SMN master controls: `SMN_MST_CNTL0`, `SMN_MST_EP_CNTL1`, and `SMN_MST_EP_CNTL2`, including response disable bits, unsupported-request handling, and per-device/per-PF error response policy.
- Reset address block `nbio_nbif0_bif_rst_bif_rst_regblk`: `HARD_RST_CTRL`, `SELF_SOFT_RST`, `SELF_SOFT_RST_2`, `BIF_GFX_DRV_VPU_RST`, `BIF_RST_MISC_CTRL*`, per-PF `DEV0_PF*_FLR_RST_CTRL`, per-PF `DEV0_PF*_D3HOTD0_RST_CTRL`, and partial `DEV1_PF0/1_FLR_RST_CTRL`.
- Interrupt and D-state status/mask groups: `BIF_INST_RESET_INTR_STS`, `BIF_PF_FLR_INTR_STS`, `BIF_D3HOTD0_INTR_STS`, `BIF_POWER_INTR_STS`, `BIF_PF_DSTATE_INTR_STS`, and matching `*_INTR_MASK` registers, plus `BIF_PF_FLR_RST` and `BIF_DEV*_PF*_DSTATE_VALUE`.

## Control Flow

There is no local runtime control flow. The declaration order is generated hardware metadata order:

1. Finish the already-open `SMN_MST_EP_CNTL5` group.
2. Emit NBIF/BIF controls for self-ring interrupts, straps, pending checks, GMI scheduling, error logging, virtual-wire signaling, clock gating, and SMN/SDP bridge behavior.
3. Enter `addressBlock: nbio_nbif0_bif_rst_bif_rst_regblk` and emit reset, interrupt, FLR, D3hot-to-D0, and D-state field maps.
4. Stop at the start comment for `DEV1_PF0_D3HOTD0_RST_CTRL`.

Runtime flow is external: NBIO 7.7 driver code includes this header with the sibling offset header, selects an NBIO register address, reads or constructs a 32-bit register value, uses the shift/mask macros to get or set fields, and writes back through AMDGPU MMIO/SMN helpers where appropriate.

## State And Data Effects

This chunk has no direct state effects. It does not read or write memory-mapped I/O, mutate driver structures, allocate memory, or acquire locks.

The macros indirectly describe hardware state and writable policy bits:

- Error-reporting state for SMN endpoint response behavior, atomic operation unsupported-request causes, DMA MP4 response errors, PASID lookup/log fields, BME error logging, and clear bits for logged conditions.
- Interrupt routing/masking state for self-ring vector control, endpoint urgent interrupt capabilities, reset/FLR/D3hot/power/D-state interrupt status, and corresponding interrupt masks.
- Power and low-power state controls for strap write-once behavior, pending-check disable bits, power-break requests, LCLK medium-grain clock gating, deepsleep enable/delay fields, D-state target/ack values, and D3hot-to-D0 reset configuration.
- Interconnect and arbitration state for GMI request weights, large request modes, pool credit allocation, BDF controls, wakeup hysteresis, early wakeup, and MMIO/DMA performance counters.
- Reset state for hard reset, self soft reset, graphics-driver VPU reset, per-PF FLR reset controls, reset misc controls, and function-level-reset trigger bits.
- Virtual-wire signaling state for NBIF SMN/SDP virtual-wire value-change disable, reset, trigger, and write-trigger controls, including low and high register halves.

Because the header does not encode access type, reset values, legal enum values, or side-effect rules, consumers must know which fields are read-only status, write-one-to-clear, sticky, mask, trigger, or normal read/write controls.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` directly includes this header and `nbio/nbio_7_7_0_offset.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h` supplies the matching register address and base-index macros. This chunk only supplies field positions and masks.
- Generic AMDGPU register helpers such as `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, `REG_GET_FIELD`, and MMIO/SMN access helpers provide the token-pasting and register access semantics these names are designed for.
- Sibling generated NBIO 7.7.0 headers, including default and SMN headers in the same directory, may provide reset/default or alternate address-space metadata for nearby code paths.
- PCIe/NBIO hardware semantics are an external dependency. Field names expose FLR, D3hot-to-D0 reset, PASID, BME, atomic operation, virtual-wire, GMI, SMN, and interrupt concepts, but this chunk does not document timing requirements or access permissions.

## Risks And Invariants

- The primary invariant is exact hardware-register-map fidelity. A one-bit shift or mask error can silently target the wrong reset, interrupt, power-management, or error-reporting bit.
- Shift/mask pairs must remain synchronized. Many groups repeat the same shape across devices, PFs, lanes, halves, or status/mask registers; generator drift in one repeated instance would compile but affect the wrong hardware function.
- Boundary risk: the chunk begins inside `SMN_MST_EP_CNTL5`; several shift definitions for device 0 and early device 1 PF fields are before line 44061, while their masks are visible here.
- Boundary risk: the chunk ends at `//DEV1_PF0_D3HOTD0_RST_CTRL`; no field macros for that register are included here, so any group-level checker must treat it as a next-chunk reference.
- Several field names include words like `MASK`, `DIS`, `CLR`, `RST`, and `TRIG` as part of the hardware field name. String tooling must distinguish semantic field names from the generated `_MASK` macro suffix.
- Reset and interrupt registers are side-effect sensitive. Status bits, mask bits, FLR triggers, D3hot-to-D0 reset controls, and clear bits are not interchangeable even when they share repeated device/PF naming.
- High-bit masks such as `0x80000000L` and multi-bit high fields with an `L` suffix should be treated as 32-bit register constants; signed arithmetic or host-width assumptions in ad hoc tooling would be brittle.
- Manual edits are high risk because this generated-style header must stay synchronized with the offset header, hardware register database, and neighboring NBIO generation variants.

## Unresolved Cross-Chunk References

- The start of `SMN_MST_EP_CNTL5` is in the previous chunk, including its register comment and earlier shift definitions.
- Register offsets and base indices for every group named here are unresolved in this chunk and must be read from `nbio_7_7_0_offset.h`.
- Reset defaults, access permissions, write-one-to-clear behavior, legal field values, and hardware sequencing requirements are not represented in this shift/mask header.
- Runtime code paths that actually read, write, clear, or poll these fields are outside this chunk; this slice only establishes compile-time bitfield constants.
- The `DEV1_PF0_D3HOTD0_RST_CTRL` field definitions begin after line 46370 and must be covered by the next chunk.
