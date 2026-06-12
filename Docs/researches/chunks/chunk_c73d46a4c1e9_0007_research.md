# Chunk Research: chunk_c73d46a4c1e9_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 14798-17178

## Scope Summary

This chunk is a generated AMD NBIO 2.3 register shift/mask header slice. It exports preprocessor constants only: no functions, structs, enums, storage, or executable control flow are defined here. The visible slice contains 2,165 `#define` entries, split almost exactly into field shift constants and field mask constants: 1,083 `__SHIFT` defines and 1,082 `_MASK` defines.

The chunk starts inside the `BIF_CFG_DEV0_SWDS_LANE_5_MARGINING_LANE_CNTL` register field block and ends inside the `RCC_STRAP1_RCC_DEV0_EPF0_STRAP4` block. It therefore depends on adjacent chunks for complete lane-5 context at the beginning and complete `RCC_STRAP1_RCC_DEV0_EPF0_STRAP4` plus following EPF0 strap blocks at the end.

## API Surface

The public API is the macro namespace consumed by AMDGPU NBIO, SMU, and SR-IOV mailbox code. Each register field is represented as:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for extracting or inserting the field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for isolating the field in a 32-bit register value.

The visible exported groups cover these main register families:

- `BIF_CFG_DEV0_SWDS_LANE_5..15_MARGINING_LANE_CNTL` and `..._STATUS`: PCIe lane margining command/status fields for receiver number, margin type, usage model, and payload.
- `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`: indirect MMIO index/data accessor fields in the `nbio_nbif0_bif_bx_pf_SYSPFVFDEC` address block.
- `RCC_STRAP0_RCC_BIF_STRAP0..6`: strap fields for BIF identity, virtualization, ASPM/LTR, link reset, doorbell, DLF, margining, S5 access, and timer/power-brake behavior.
- `RCC_STRAP0_RCC_DEV0_PORT_STRAP0..9`: downstream/root-port capability straps for device ID, subsystem IDs, PCIe capabilities, link speed/width, latency, ACS, atomic ops, virtual channels, port/bus/device/function numbering, and power budget data.
- `RCC_STRAP0_RCC_DEV0_EPF0_STRAP*` and `RCC_STRAP0_RCC_DEV0_EPF1_STRAP*`: endpoint-function straps for device/revision IDs, SR-IOV, class code, ARI/AER/ACS/ATS/PASID/page-request capabilities, MSI/MSI-X, FLR/PME, BAR aperture sizing, VGA disable, VF BAR/MSI fields, and aperture resize support.
- `RCC_EP_DEV0_0_EP_PCIE_*`: endpoint PCIe control/status fields, including interrupt control/status, config decode enables, LTR transmit control, DPA capability/control/substate allocation, PME timer, TX/RX control, requester ID, error control, and speed straps.
- `RCC_DWN_DEV0_0_DN_PCIE_*`: downstream device control, hidden config decode, RX/FLR, bus, function strap, clock PM, and completion timeout fields.
- `RCC_DWNP_DEV0_0_*` plus `RCC_DEV0_0_RCC_*`: downstream-port/RCC common controls for error handling, RX policy, link speed, link bandwidth notification, VDM support, margining capability parameters, bus/PMI behavior, feature-control policy, link-down entry/exit, common link timers, requester ID restore, LTR latency, and MH arbitration.
- `BIF_BME_STATUS` and `BIF_ATOMIC_ERR_LOG`: BME-low DMA status/clear and unsupported atomic-operation error/clear bits.
- `DOORBELL_SELFRING_GPA_APER_*`: self-ring doorbell GPA aperture base and control fields.
- `HDP_*_COHERENCY_FLUSH_CNTL`, `GPU_HDP_FLUSH_REQ`, and `GPU_HDP_FLUSH_DONE`: HDP register/memory flush controls and per-engine flush request/done bits for CP0-CP9 and SDMA0-SDMA1.
- `BIF_TRANS_PENDING`, `NBIF_GFX_ADDR_LUT_BYPASS`, and `MAILBOX_*`: transaction pending status, GFX address LUT bypass, and VF/PF mailbox transmit/receive/control/interrupt fields.
- `BIF_VMHV_MAILBOX`: VM/HV mailbox command, data, valid/ack, and interrupt bits.
- `SHADOW_*`, `SUC_INDEX`, and `SUC_DATA`: shadow PCI configuration register fields and SUC indirect access fields.
- `RCC_STRAP1_*`, `RCC_DEV1_PORT_STRAP*`, and `RCC_DEV2_PORT_STRAP*`: a second/internal strap namespace plus DEV1/DEV2 port strap replicas for the same classes of downstream-port, BIF, and EPF0 capability fields.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is compile-time macro substitution by consumers such as `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_NO_KIQ`, and `WREG32_NO_KIQ`. Consumer code reads or writes a register offset from `nbio_2_3_offset.h`, combines it with the field constants from this header, then masks/shifts values into hardware register words.

The chunk influences runtime paths indirectly:

- HDP flush paths in `amdgpu/nbio_v2_3.c` use the related `BIF_BX_PF_GPU_HDP_FLUSH_DONE__*` masks from the same header family, while this chunk exposes the shorter `GPU_HDP_FLUSH_REQ`/`GPU_HDP_FLUSH_DONE` aliases for the same CP/SDMA bit layout in this address block.
- Doorbell self-ring aperture setup in `amdgpu/nbio_v2_3.c` uses `DOORBELL_SELFRING_GPA_APER_EN`, `...MODE`, and `...SIZE` fields with the `BIF_BX_PF_DOORBELL_SELFRING_GPA_APER_CNTL` register. This chunk contains the unprefixed `DOORBELL_SELFRING_GPA_APER_CNTL` field aliases for the same control bit layout.
- SR-IOV mailbox handling in `amdgpu/mxgpu_nv.c` reads and writes `MAILBOX_MSGBUF_*` and `MAILBOX_INT_CNTL` registers whose field definitions are visible here.
- SMU power code in `pm/swsmu/smu11/navi10_ppt.c` and `sienna_cichlid_ppt.c` includes this header and reads BIF strap fields to derive platform capabilities.

## State Model

This header declares no C state, but its constants describe persistent hardware state in NBIO/RCC/BIF register blocks:

- Strap registers represent boot/configuration state for PCIe root-port and endpoint-function capabilities. Many are read as capability descriptors, but some AMDGPU paths also write selected strap-timer fields when programming ASPM/LTR policy.
- Margining registers represent lane-specific PCIe margining command/status state across lanes 5-15 in this slice.
- Doorbell self-ring aperture registers define a base address and enable/mode/size state for GPU doorbell routing.
- HDP flush request/done registers represent synchronization state for CP and SDMA engines.
- Mailbox registers are shared communication state between guest/host or VF/PF contexts, with valid/ack and interrupt bits carrying protocol state.
- Shadow and SUC registers model indirect or shadowed configuration state, not ordinary driver-owned memory.

Because these are MMIO/config-register fields, stale or incorrect masks can change hardware behavior even though the header itself has no runtime state.

## Dependencies

Primary compile-time dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`: provides the matching `mm*` register offsets and base indices. This chunk only provides field positions and masks.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`: companion default-value header included with this mask header by NBIO code.
- AMDGPU register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15`, `RREG32_SOC15`, `WREG32_SOC15`, and no-KIQ accessors, which rely on the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.

Observed local consumers include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`

The header also shares naming and bit-layout patterns with other generated ASIC headers, but this chunk should be interpreted specifically as NBIO 2.3 data.

## Risks

- Boundary incompleteness: line 14798 starts after three lane-5 control shifts already appeared in the previous chunk, and line 17178 stops before the remaining `RCC_STRAP1_RCC_DEV0_EPF0_STRAP4` masks. Any automated per-register summary must merge adjacent chunks before declaring complete register coverage.
- Alias ambiguity: this file contains both prefixed and unprefixed versions of similar field layouts in different address blocks. For example, `BIF_BX_PF_DOORBELL_SELFRING_GPA_APER_CNTL__*` appears elsewhere in the same header, while this chunk contains `DOORBELL_SELFRING_GPA_APER_CNTL__*`. Consumers must pair the correct field namespace with the correct `mm*` offset.
- Hardware safety: single-bit errors in fields like `ERR_REPORTING_DIS`, `AER_*`, `ACS_*`, `PASID_*`, `ATS_*`, `SRIOV_*`, mailbox valid/ack, or HDP flush done/request masks can cause security, virtualization, interrupt, error-reporting, or cache-coherency failures.
- Generated-header drift: these macros likely originate from an ASIC register database. Manual edits risk diverging from hardware specifications and from companion offset/default headers.
- Register width assumptions: masks are 32-bit-style constants with an `L` suffix. Consumers should continue using unsigned 32-bit register access patterns to avoid sign/width surprises on unusual build targets.
- Duplicate repeated strap layouts for DEV0/DEV1/DEV2 and `RCC_STRAP0`/`RCC_STRAP1` are easy to confuse during manual lookup. A textually similar field may target a different physical port or internal strap block.

## Unresolved Cross-Chunk References

- Previous chunk: completes `BIF_CFG_DEV0_SWDS_LANE_5_MARGINING_LANE_CNTL` setup by defining the lane-5 receiver number, margin type, and usage model shifts before line 14798. It also contains lanes 0-4 and the earlier broader register context.
- Next chunk: completes `RCC_STRAP1_RCC_DEV0_EPF0_STRAP4` by adding the missing masks for FLR, PME support, interrupt pin, and aux power support, then continues with `RCC_STRAP1_RCC_DEV0_EPF0_STRAP5`, `STRAP8`, and likely more EPF/port/VF strap fields.
- Whole-file merge should reconcile the short aliases in this chunk with fully qualified `BIF_BX_PF_*` and VF-specific variants elsewhere in the same header.
- Runtime semantics for many strap fields are not encoded in this header; they require the NBIO register specification or consumer code in `nbio_v2_3.c`, SMU PPT files, and SR-IOV mailbox code.
