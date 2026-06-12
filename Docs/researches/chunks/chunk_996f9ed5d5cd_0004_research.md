# Chunk Research: chunk_996f9ed5d5cd_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`
Line range: 7349-9406

## Scope

This chunk is the final slice of the generated AMD NBIO 7.11.0 register-offset header. It contains only preprocessor definitions and generated address-block comments: `reg...` register offset macros plus mostly matching `reg..._BASE_IDX` macros. There are no C functions, structs, enums, inline helpers, executable statements, local includes, or runtime branches in this range.

The chunk starts in the tail of the `nbio_nbif0_rcc_ep_dev0_RCCPORTDEC` block, after the offset for `regRCC_EP_DEV0_0_EP_PCIEP_RESERVED` has already appeared in the previous chunk. It then covers additional RCC port decode blocks, BIF reset/misc/RAS/SION blocks, BIF_BX system/PF/BIF decoder blocks for multiple apertures, GDC doorbell decode blocks, and ends with the file's closing `#endif`.

## APIs And Definitions

The exported API surface is the set of C preprocessor constants used by AMDGPU register access code. Visible macros follow the generated offset-header shape:

- Register offset macros such as `regRCC_DWN_DEV1_DN_PCIE_CNTL`, `regHARD_RST_CTRL`, `regBIFC_MISC_CTRL0`, `regBIF_BX0_PCIE_INDEX`, `regBIF_BX_PF2_GPU_HDP_FLUSH_REQ`, and `regGDC2_BIF_DOORBELL_FENCE_CNTL`.
- Base-index companion macros such as `regRCC_DWN_DEV1_DN_PCIE_CNTL_BASE_IDX`, which identify the register aperture/base selector used by the AMD register access framework.
- Address-block comments such as `// addressBlock: nbio_nbif0_bif_misc_bif_misc_regblk` and `// base address: ...`, which are not C-visible symbols but preserve generated block grouping.

Within lines 7349-9406 there are 1,888 `#define` lines: 946 register offset macros and 942 `_BASE_IDX` macros. Five visible offset macros do not have a visible `_BASE_IDX` companion in this slice: `regBIF_DMA_MP4_ERR_LOG`, `regBIF_PASID_ERR_LOG`, and `regBIF_BX_PF0_BIF_ATOMIC_ERR_LOG` through `regBIF_BX_PF2_BIF_ATOMIC_ERR_LOG`.

Major visible address-block families:

- `RCCPORTDEC` blocks at base `0x10131000`, `0x10131200`, and `0x10131400`: endpoint, downstream, and downstream-port PCIe controls for DEV0/DEV1/DEV2. These include scratch/control/config, interrupt control/status, RX/TX control, requester ID, error control, link-speed control, LTR reporting, PME, DPA capability/control/latency, and DPA substate power allocation aliases.
- `rcc_strap_rcc_strap_internal`: a small strap block exporting `regRCC_STRAP0_RCC_DEV0_EPF0_STRAP0` and `regRCC_DEV0_EPF5_STRAP4`.
- `bif_rst_bif_rst_regblk`: hard/self reset controls, BIF misc reset controls, per-device/per-function FLR reset controls, reset/power/D-state interrupt status and masks, PF FLR reset, device PF D-state values, D3hot-to-D0 reset controls, and per-port D-state values.
- `bif_misc_bif_misc_regblk`: scratch/interrupt-line controls, outstanding VC allocation, BIFC misc and LC timer controls, DMA attribute override/control registers, BME/PASID/error logging, SDP/SMN/NBIF power-management controls, performance counters, virtual wire controls, timeout detection, credit allocation, Z10 controls, BDF controls, and high/low performance counter halves.
- `nbif_sion_SIONDEC`: SION CL0/CL1/CL2 arbitration and credit tables, including read-response, write-response, request burst targets/time slots, request/data/read-response/write-response pool credit allocation, and global SION control registers.
- `bif_ras_bif_ras_regblk`: BIFL RAS central control/status, leaf controls/statuses, IOHUB RAS interrupt handling control, and VWR-from-IOHUB reporting.
- `BIFDEC1`, `SYSDEC`, `SYSPFVFDEC`, and `BIFPFVFDEC1` aperture variants: repeated RCC DEV0 endpoint/downstream definitions plus BIF_BX system, PF, BIF, strap, and PF/VF registers for `BX0`, `BX1`, and `BX2`.
- `GDCDEC` and `GDC_LINEAR_REGION`: GDC0/GDC1/GDC2 doorbell and queue-related offsets, including A2S queue arbitration, NBIF GFX doorbell status, SDMA/IH/VCN/RLC/CSDMA/VPE doorbell ranges, ATDMA misc control, and doorbell fence control.

## Control Flow

There is no executable control flow in this chunk. The only ordering is generated register-map ordering by hardware address block.

The typical downstream flow is compile-time expansion:

1. Driver code includes this offset header and the matching `nbio_7_11_0_sh_mask.h` field header.
2. AMDGPU/SOC15 register helpers receive a register macro and its `_BASE_IDX` companion, often by token-pasting convention.
3. The helper combines the base index and offset to read, write, poll, or update the selected MMIO register.
4. Field-level interpretation comes from sibling shift/mask macros or hardware knowledge, not from this offset header.

This chunk can still affect runtime behavior indirectly. A wrong offset or base index would redirect later PCIe, reset, RAS, doorbell, mailbox, flush, power-management, or performance-counter accesses to the wrong hardware register.

## State And Data Effects

The chunk has no mutable software state and performs no reads or writes itself. It defines static hardware register identities for NBIO 7.11.0.

State represented by consumers includes:

- PCIe endpoint/downstream-port configuration and status for RCC device ports.
- Function-level reset, D3hot/D0 reset, PF FLR, reset interrupt, power interrupt, and D-state status/control state.
- BIF/NBIF miscellaneous control state: DMA attributes, BME/PASID error state, SMN master controls, SDP controls, timeout detection, power-break/Z10 state, virtual-wire state, and BDF controls.
- SION arbitration and credit allocation state across client groups.
- BIF RAS central/leaf status and interrupt-reporting controls.
- BIF_BX host/system-facing registers: PCIE index/data windows, BIOS/SBIOS scratch registers, interrupt controls, GFX MMIO remap CAM tables, resets, BACO exit timing, memory type, address LUTs, HDP flush/invalidate controls, ring-buffer registers, mailbox buffers, doorbell aperture controls, and GPUIOV sizing.
- GDC doorbell range state for SDMA, IH, VCN, RLC, CSDMA, and VPE clients.

The visible base-index values are not uniform. Many NBIF0 main-aperture blocks use base index `5`; `GDC0/GDC1` use base index `3`; `BX1` and related `:1` BIFDEC blocks use base indices `0`, `1`, and `2`; `BX2` returns to base index `5` with large `0x2ffc....` offsets. These differences are part of the generated register contract, not incidental formatting.

## Dependencies

- This chunk depends on the header context before line 7349 for the license, include guard opening, earlier address blocks, and the beginning of the `RCC_EP_DEV0_0` block.
- The final `#endif` at line 9406 closes an include guard opened outside this chunk.
- Consumers depend on AMDGPU register access infrastructure that pairs `reg...` offset macros with `reg..._BASE_IDX` macros. Typical helper families include SOC15/NBIO register read/write/update helpers that use exact generated macro names.
- Field semantics are external to this file. Consumers need `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h` or hardware register specifications to interpret individual bitfields safely.
- Related generated headers such as `nbio_7_11_0_default.h` and neighboring NBIO version headers may provide default values or comparable register maps, but this file is the NBIO 7.11.0 offset contract.

## Risks And Invariants

- Manual edits are high risk because these constants mirror ASIC register decode tables. A one-value drift can compile cleanly while sending MMIO accesses to the wrong register.
- The chunk starts mid-block. `regRCC_EP_DEV0_0_EP_PCIEP_RESERVED_BASE_IDX` appears at line 7349 without its offset macro in this chunk, so standalone pair-count checks will see an expected boundary imbalance.
- Most register offsets have a matching `_BASE_IDX`; the five visible exceptions listed above should be treated carefully during validation. They may be generated intentional omissions, but they break the otherwise regular offset/base-index pairing pattern.
- Duplicate numeric offsets within DPA and alias groups appear intentional. Examples include DPA latency/control/substate aliases sharing the same offset for RCC EP blocks, and PF/BIF aliases across aperture-specific blocks. Deduplicating by numeric value would remove source-level API names used by callers.
- Repeated blocks are similar but not identical across `DEV0`, `DEV1`, `DEV2`, `BX0`, `BX1`, and `BX2`. Mechanical normalization could erase real aperture differences, especially base-index values and large remapped `0x2ffc....` offsets.
- Address-block comments do not affect compilation, but they are important generated metadata for reviewers and tooling. Moving definitions across comments can misrepresent the hardware decode region even if macro values are unchanged.
- The `#endif` is required for the full header. Dropping or duplicating it during merge would break include behavior.

## Unresolved Cross-Chunk References

- Prior chunk: the beginning of the `nbio_nbif0_rcc_ep_dev0_RCCPORTDEC` block, including the offset macro paired with `regRCC_EP_DEV0_0_EP_PCIEP_RESERVED_BASE_IDX`.
- Earlier chunks: the include guard opening and earlier NBIO address blocks needed to understand the full file ordering and all base-index regions.
- External sibling headers: shift/mask definitions and default values are outside this chunk, so bit-level meanings, reset values, legal values, and side effects cannot be derived from this report alone.
- Driver consumers are outside this chunk. This report identifies the register-offset API but does not prove which macros are actively used by NBIO, PCIe, BACO, RAS, doorbell, mailbox, or virtualization paths.
- Hardware generation source data is not visible. Repeated aliases, missing base-index companions, and reserved/address gaps should be verified against the authoritative register database rather than inferred from local pattern matching.
