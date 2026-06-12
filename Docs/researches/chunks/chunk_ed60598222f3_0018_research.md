# Chunk Research: chunk_ed60598222f3_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 41613-43978

## Scope

This chunk is a middle slice of the generated NBIO 7.2.0 shift/mask header. It contains C preprocessor constants for bit positions and bit masks, not executable code. The range starts inside the `RCC_DWNP_DEV0_1_PCIE_RX_CNTL` field list, continues through several NBIO/RCC/BIF address blocks, and ends inside the `RCC_STRAP2_RCC_DEV0_EPF1_STRAP2` field list.

The visible address blocks are:

- Tail of `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`, covering downstream PCIe RX control, link-speed strap fields, link-control notification disables, multi-function strap, and LTR message information.
- `nbio_nbif0_rcc_dev0_BIFDEC1`, covering RCC device/root-complex control, BACO/reset, VDM support, PCIe margining parameters, GPU IOV/host VM, console IOV, peer register and frame-buffer ranges, bus/request sizing, config apertures, XDMA bounds, feature-control bits, bus/dev/function number tracking, requester-ID restore, LTR switch control, and memory-hub arbitration.
- `nbio_nbif0_bif_bx_BIFDEC1`, covering BIF_BX strap/pinstrap, bus control, scratch/reset/interrupt controls, pad controls, doorbell and FB enables, VF enable/status bitmaps, HDP remap flush controls, ring-buffer registers, mailbox index, GPUIOV config sizing, and S5 memory power controls.
- `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`, covering PF1 BME status, atomic error logging, doorbell self-ring GPA aperture, HDP coherency flush/invalidate controls, per-engine GPU HDP flush request/done bitmaps, transaction-pending status, LUT bypass, PF mailbox buffers/control/interrupts, and VM/HV mailbox control.
- Start of `nbio_nbif0_rcc_strap_rcc_strap_internal`, covering port straps for devices 0-2, BIF straps, and endpoint-function straps for dev0 function 0 plus the beginning of dev0 function 1.

## APIs And Data Defined

The API surface is the set of `#define` constants named in the generated form:

- `<REGISTER>__<FIELD>__SHIFT`, giving the low bit position of a register field.
- `<REGISTER>__<FIELD>_MASK`, giving the field mask within the 32-bit register value.

There are 2,167 visible `#define` lines in this requested range, grouped under 186 register comments. Consumers use these names with matching register offset constants from `nbio_7_2_0_offset.h` and field helper macros such as `REG_GET_FIELD`, `REG_SET_FIELD`, `WREG32_SOC15`, `RREG32_SOC15`, and `SOC15_REG_OFFSET`.

Important visible field families include:

- PCIe downstream and RCC control fields: `RCC_DWNP_DEV0_1_PCIE_RX_CNTL`, `RCC_DWNP_DEV0_1_PCIE_LC_SPEED_CNTL`, `RCC_DEV0_1_RCC_BUS_CNTL`, `RCC_DEV0_1_RCC_FEATURES_CONTROL_MISC`, and `RCC_DEV0_1_RCC_VDM_SUPPORT`.
- Virtualization and address-range fields: `RCC_DEV0_1_RCC_GPUIOV_REGION`, `RCC_DEV0_1_RCC_GPU_HOSTVM_EN`, console IOV offset/stride registers, peer register ranges, peer FB offsets, `BIF_BX1_VF_REGWR_EN`, `BIF_BX1_VF_DOORBELL_EN`, `BIF_BX1_VF_FB_EN`, and their status bitmaps.
- Doorbell and interrupt fields: `BIF_BX1_BIF_DOORBELL_CNTL`, `BIF_BX1_BIF_DOORBELL_INT_CNTL`, `BIF_BX1_INTERRUPT_CNTL`, `BIF_BX1_INTERRUPT_CNTL2`, `BIF_BX_PF1_DOORBELL_SELFRING_GPA_APER_*`, and `BIF_BX_PF1_MAILBOX_INT_CNTL`.
- HDP/coherency fields: `BIF_BX1_REMAP_HDP_*_FLUSH_CNTL`, `BIF_BX_PF1_HDP_*_COHERENCY_*_CNTL`, and the wide per-client `BIF_BX_PF1_GPU_HDP_FLUSH_ONLY_REQ`, `BIF_BX_PF1_GPU_HDP_INVALIDATE_ONLY_REQ`, `BIF_BX_PF1_GPU_HDP_FLUSH_REQ`, and `BIF_BX_PF1_GPU_HDP_FLUSH_DONE` bitmaps.
- Endpoint strap capability fields: port straps for link speeds, lane counts, ASPM/L1SS, atomic operations, link equalization, hotplug, power management, and target link speed; BIF straps for lane reversal, ASPM timers, compliance behavior, SMN error behavior, emergency power reduction, and power-brake timing; endpoint-function straps for device/vendor IDs, revision IDs, SR-IOV, ARI/AER/ACS/ATS, PASID, page request, MSI/MSI-X, resize BAR, FLR, PME, class code, aperture sizes, VGA disable, VF mapping, and GPUIOV VSEC revision.

Some registers expose whole-register fields, for example `RCC_DWNP_DEV0_1_LTR_MSG_INFO_FROM_EP__LTR_MSG_INFO_FROM_EP_MASK 0xFFFFFFFFL`, config/aperture size masks, mailbox data DWORD masks, and ring-buffer address/data masks. Others expose one bit per client or VF, such as the VF enable/status and HDP flush request/done bitmaps.

## Control Flow

There is no runtime control flow in this chunk. Its effect on control flow is indirect through compile-time macro expansion in driver code:

1. NBIO code includes `nbio_7_2_0_offset.h` and this shift/mask header.
2. Driver routines read a register with a `reg...` offset macro.
3. Field helper macros combine the register value with the matching `__SHIFT` and `_MASK` constants to extract, set, clear, or poll one field.
4. The modified value is written back, or a mask is used as a polling/reference bit in an operation such as HDP flush completion.

For example, `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes this header and uses the same generated mask convention for NBIO operations such as strap revision reads, FB enable programming, doorbell aperture programming, interrupt control, and HDP flush request/done offsets. This requested slice is mostly the `_DEV0_1`, `BIF_BX1`, and `PF1` side of that generated register family; nearby code also uses analogous `_BX0`/`PF0` symbols.

## State And Data Effects

The chunk itself has no mutable state. The constants describe hardware state fields that consumers may read or modify through MMIO:

- PCIe link, request, completion, and error behavior through RCC and downstream-port control fields.
- PCIe capability advertisement and strap-derived configuration, including speed, lane width, ASPM/L1SS, atomic operation support, FLR, MSI/MSI-X, PASID, ATS/ACS/AER, SR-IOV, BAR/aperture sizing, class/vendor/device IDs, and power-management capability bits.
- GPU virtualization state such as VF register-write, doorbell, and framebuffer access enables/status; console IOV offsets/strides; GPUIOV config sizes; and VF aperture/resize BAR properties.
- Doorbell routing and interrupt generation state, including self-ring GPA aperture base/control and monitor interrupt fields.
- HDP flush/invalidate state, including per-client request/done bits for graphics, SDMA, VCN, JPEG, IH, RLC, semaphores, and related clients.
- Mailbox state for PF1 transmit/receive DWORDs, mailbox control, interrupt enable/status fields, and VM/HV mailbox selectors/status.
- Reset, BACO, S5 memory power, pad, wake, VAUX, clock-request, and power-brake related state.

Because these are bitfield definitions, numeric correctness is the data contract. The source of truth for the absolute register address is outside this chunk in the generated offset header, while this chunk supplies how to interpret the 32-bit value at that address.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes `nbio/nbio_7_2_0_offset.h` and `nbio/nbio_7_2_0_sh_mask.h`.
- Matching register address macros are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`; this chunk only defines fields, not register offsets or base indexes.
- SOC15 access and bitfield helper macros provide the operational dependency layer, including `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- The same register families appear in related generated headers such as `nbif_6_3_1_sh_mask.h` and other NBIO versions. They are useful for comparison but are not interchangeable contracts.
- Hardware meaning depends on the NBIO 7.2.0 register specification and PCIe concepts such as AER, ACS, ATS, PASID, SR-IOV, FLR, MSI/MSI-X, ASPM, LTR, and BAR sizing.

## Risks And Invariants

- Shift and mask pairs must stay consistent. A wrong shift with a correct mask, or vice versa, can silently program the wrong bits.
- Macro names are part of the API. Token-pasting and field-helper consumers require exact register and field spelling, including instance/function suffixes such as `DEV0_1`, `BIF_BX1`, `PF1`, `DEV0_F0`, and `DEV0_F1`.
- Instance numbering is easy to confuse. This chunk contains `_BX1` and `PF1` definitions, while many visible consumers in `nbio_v7_2.c` use analogous `_BX0` and `PF0` definitions; copying masks across instances without checking the matching offset/header family could target the wrong hardware block.
- Many fields are security- or isolation-sensitive: VF access enables, SR-IOV straps, doorbell routing, host VM/IOV controls, ACS/ATS/PASID/page-request bits, and mailbox controls can affect guest isolation, DMA routing, and host/device communication.
- HDP flush request/done masks are synchronization primitives. Missing a client bit, using a request mask as a done mask, or polling the wrong PF instance can cause stale CPU-visible data, hangs, or false completion.
- Strap fields are often sampled/configuration-derived rather than ordinary runtime controls. Treating all strap bits as freely writable runtime state may not match hardware behavior.
- Several comments identify registers with no visible fields in this range, such as `RCC_STRAP2_RCC_BIF_STRAP6`; generated gaps should not automatically be treated as missing implementation.
- Whole-register masks such as `0xFFFFFFFFL` and multi-bit masks such as `0xFFFF0000L` require callers to shift after masking or use helper macros; direct boolean tests can misinterpret encoded fields.

## Unresolved Cross-Chunk References

- The chunk starts after the first field of `RCC_DWNP_DEV0_1_PCIE_RX_CNTL`; `RX_IGNORE_MAX_PAYLOAD_ERR__SHIFT` and the preceding downstream-port context are in the previous chunk.
- The previous address block `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1` begins before this range, so the complete downstream-port block cannot be summarized from this chunk alone.
- The chunk ends inside `RCC_STRAP2_RCC_DEV0_EPF1_STRAP2`. Later masks for that register, additional dev0 function 1 strap fields, following endpoint-function strap registers, and the rest of the generated header are outside this range.
- The matching offset definitions for all named registers are outside this chunk in `nbio_7_2_0_offset.h`; absolute MMIO addresses cannot be resolved from this file slice alone.
- Actual read/write sequences, reset ordering, polling loops, and ASIC-specific workarounds are outside this generated header, primarily in NBIO and amdgpu SOC15 implementation files.
- The hardware register database or generator that produced this header is not present in the chunk, so intentional gaps, reserved bits, and strap reset values remain external knowledge.
