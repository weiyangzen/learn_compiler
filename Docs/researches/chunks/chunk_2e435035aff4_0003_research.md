# Chunk Research: chunk_2e435035aff4_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`
Line range: 4956-7390

## Scope

This chunk is a generated AMD NBIF 6.3.1 register-offset header slice. It contains only preprocessor `#define` constants: register offset macros named `reg...` and their companion `reg..._BASE_IDX` macros. There are no C types, functions, inline helpers, executable statements, or local comments beyond address-block annotations.

The range starts in the middle of the `nbif_pciemsix_0_usb_MSIXTDEC` address block, continues through several complete NBIF/RCC/BIF blocks, and ends in the middle of the `nbif_bif_misc_bif_misc_regblk` block. The line range contains 2,403 `#define` lines: 1,201 register-offset macro definitions and 1,202 `BASE_IDX` definitions. The extra base-index entry is because line 4956 is `regPCIEMSIX_VECT33_ADDR_LO_BASE_IDX`; the matching `regPCIEMSIX_VECT33_ADDR_LO` offset is on the previous line outside this chunk.

## APIs and Macro Surface

- `regPCIEMSIX_VECT33_*` through `regPCIEMSIX_VECT255_*`: MSI-X table offsets for USB/NBIF vector entries. Each complete vector has `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` offsets plus matching `_BASE_IDX` macros. In this chunk, vector 33 is partial at the start, vectors 34-255 are complete.
- `regRCC_PFC_USB_RCC_PFC_*`: USB PFC register offsets for `LTR_CNTL`, `PME_RESTORE`, `STICKY_RESTORE_0` through `STICKY_RESTORE_5`, and `AUXPWR_CNTL`.
- `regRCC_PFC_PD_CONTROLLER_RCC_PFC_*`: PD-controller PFC offsets with the same layout as the USB PFC group.
- `regPCIEMSIX_PBA_0` through `regPCIEMSIX_PBA_7`: MSI-X pending-bit-array offsets for the `nbif_pciemsix_0_usb_MSIXPDEC` block.
- `regSHADOW_COMMAND`, `regSHADOW_BASE_ADDR_1`, `regSHADOW_BASE_ADDR_2`, `regSHADOW_IRQ_BRIDGE_CNTL`, `regSUC_INDEX`, and `regSUC_DATA`: shadow-register and SUC indexed-access offsets.
- `regSUM_INDEX`, `regSUM_DATA`, and `regSUM_INDEX_HI`: software-use/SUM indexed-access offsets.
- `regRCC_STRAP1_RCC_DEV0_PORT_STRAP*`, `regRCC_DEV1_PORT_STRAP*`, `regRCC_DEV2_PORT_STRAP*`, `regRCC_STRAP1_RCC_BIF_STRAP*`, and `regRCC_*_EPF*_STRAP*`: RCC strap register offsets for device ports, BIF straps, and endpoint-function straps.
- `regHARD_RST_CTRL`, `regRSMU_SOFT_RST_CTRL`, `regSELF_SOFT_RST`, `regBIF_GFX_DRV_VPU_RST`, `regBIF_RST_MISC_CTRL*`, `regDEV0_PF*_FLR_RST_CTRL`, interrupt status/mask offsets, `regBIF_PF_FLR_RST`, `regBIF_DEV0_PF*_DSTATE_VALUE`, `regDEV0_PF*_D3HOTD0_RST_CTRL`, `regBIF_PORT0_DSTATE_VALUE`, and `regBIF_USB_SHUB_RS_RESET_CNTL`: BIF reset, FLR, D-state, and interrupt-control offsets.
- `regREGS_ROM_OFFSET_CTRL`, `regNBIF_STRAP_BIOS_CNTL`, `regMISC_SCRATCH`, `regINTR_LINE_POLARITY`, `regINTR_LINE_ENABLE`, `regOUTSTANDING_VC_ALLOC`, and `regBIFC_*` through `regBIFC_PERF_CNTL_1`: beginning of the BIF misc register block, including DMA attribute override, BME logging, timer, PASID, SDP, ATHUB, and performance-control offsets.

Every visible `_BASE_IDX` macro expands to `5`. Callers of these generated headers typically combine a `reg...` offset with the same-named `_BASE_IDX` through AMDGPU register access macros; this chunk itself does not define those accessors.

## Address Blocks

- Continuing prior block: `nbif_pciemsix_0_usb_MSIXTDEC`, base address `0x10179000`, visible here as MSI-X vector-table offsets from `0x1e085` through `0x1e3ff`, with the first visible line being the base index for `0x1e084`.
- `nbif_rcc_pfc_usb_RCCPFCDEC`, base address `0x10134400`, offsets `0xd140` through `0xd148`.
- `nbif_rcc_pfc_pd_controller_RCCPFCDEC`, base address `0x10134600`, offsets `0xd1c0` through `0xd1c8`.
- `nbif_pciemsix_0_usb_MSIXPDEC`, base address `0x10179000`, offsets `0x1e400` through `0x1e407`.
- `nbif_rcc_shadow_reg_shadowdec`, base address `0x10130000`, sparse offsets `0xc001`, `0xc004`, `0xc005`, `0xc00f`, `0xc038`, and `0xc039`.
- `nbif_bif_swus_SUMDEC`, base address `0x1013b000`, offsets `0xec38`, `0xec39`, and `0xec3b`.
- `nbif_rcc_strap_rcc_strap_internal`, base address `0x10100000`, strap offsets across `0xc400` through `0xd90e`.
- `nbif_bif_rst_bif_rst_regblk`, base address `0x10100000`, reset/status/mask/D-state offsets across `0xe000` through `0xe231`.
- Beginning of `nbif_bif_misc_bif_misc_regblk`, base address `0x10100000`, visible offsets `0xcc23`, `0xcc81`, and `0xe800` through `0xe831`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order in a generated offset namespace. That order still encodes hardware-layout structure:

- MSI-X vector-table offsets are monotonic and regular: each complete vector consumes four consecutive offsets in `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, `CONTROL` order.
- MSI-X PBA offsets immediately follow the vector table in the same base block.
- PFC blocks for USB and PD controller use identical register naming and relative spacing at different base offsets.
- Strap macros are grouped by device/port/function and have intentional gaps where hardware exposes only selected strap numbers for some endpoint-function groups.
- Reset and misc blocks group related status, mask, and control registers, but with sparse offsets where reserved hardware addresses are omitted.

## State and Data Model

The state represented here is external hardware register state, not in-memory C state. The macro names describe hardware-visible categories:

- MSI-X table state: interrupt target address low/high, message data, and vector control per vector.
- MSI-X pending state: PBA words `0` through `7`.
- Power/function-controller state: LTR, PME restore, sticky restore, and auxiliary power control for USB and PD-controller blocks.
- Shadow/SUC/SUM indexed state: index/data pairs and shadow bridge/base controls.
- Strap state: device, port, BIF, and endpoint-function straps. These likely represent latched configuration or firmware-programmed strap fields.
- BIF reset and power-transition state: hard/soft reset controls, FLR controls, interrupt status/mask registers, PF D-state values, and D3hot-to-D0 reset controls.
- BIF misc state: interrupt line controls, outstanding VC allocation, BIFC miscellaneous controls, DMA attribute overrides, BME error logs, PASID controls/status, SDP controls, ATHUB activity control, and performance counter controls.

The constant `BASE_IDX` value `5` is part of the register addressing model used by AMDGPU generated register headers. Consumers must keep each offset paired with the correct base-index macro.

## Dependencies

- The chunk depends on the enclosing header guard, file-level generated-header conventions, and earlier/later address-block definitions in `nbif_6_3_1_offset.h`.
- It is paired conceptually with corresponding mask/shift headers, commonly named like `nbif_6_3_1_sh_mask.h`, which define field-level bit masks for these register offsets. This chunk only gives addresses.
- Downstream users depend on AMDGPU/NBIF register access infrastructure that accepts `reg...` offset and `reg..._BASE_IDX` constants, such as generated read/write helper macros elsewhere in the driver tree.
- The source of truth is likely AMD hardware register generation data. Manual edits would risk diverging from the ASIC register database.
- Address-block comments are needed to interpret the same offset namespace against the correct NBIF block/base. The macros themselves do not carry the full byte base address.

## Risks and Fragile Areas

- The chunk begins on a dangling `_BASE_IDX` macro for `regPCIEMSIX_VECT33_ADDR_LO`; any per-chunk parser that assumes offset/base pairs are fully contained in this range will report an unmatched base-index entry.
- The MSI-X vector table is highly regular; a one-step offset error would shift all later interrupt vector macros. The visible sequence remains regular through `regPCIEMSIX_VECT255_CONTROL` at `0x1e3ff`.
- The strap section intentionally has sparse numbering. Missing suffixes such as some `STRAP1`, `STRAP7`, `STRAP8`, or `STRAP9` entries in endpoint-function groups should not automatically be treated as omissions without checking the hardware spec or generated source data.
- Several address blocks share base address `0x10100000` but use different offset ranges. Consumers must not infer a unique functional block from base address alone.
- The chunk ends at `regBIFC_PERF_CNTL_1_BASE_IDX`, while the misc block continues after this range. A report or tool built only from this chunk will miss later BIFC performance counters, power-break, atomic-error, or other misc registers.
- Register offsets alone do not encode access permissions, reset values, side effects, write-one-to-clear behavior, or field semantics. Those must come from mask/shift headers and hardware documentation.

## Unresolved Cross-Chunk References

- The start of `nbif_pciemsix_0_usb_MSIXTDEC` is before this chunk. It contains earlier MSI-X vectors and the missing `regPCIEMSIX_VECT33_ADDR_LO` offset paired with line 4956.
- The `nbif_bif_misc_bif_misc_regblk` block continues after line 7390. Later macros complete the BIFC performance-counter and misc-control family that starts here.
- Field masks, shifts, and bit-level semantics for all registers are outside this offset header chunk.
- Call sites that read or write these macros are outside this file; this chunk does not show which registers are actually used by the Linux AMDGPU driver for NBIF 6.3.1.
- The generation provenance and ASIC-specific register database are not visible here, so intentional sparse ranges and reserved holes cannot be independently validated from this chunk alone.
