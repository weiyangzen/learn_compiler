# Chunk Research: chunk_8aecfb61f502_0048

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 114825-117411

## Scope

This chunk is a generated-style NBIO 7.0 register shift/mask header slice. It defines C preprocessor constants for bitfield extraction and update in AMD GPU NBIO, BIF, PCIe, RCC, and GDC register blocks. The range contains 2,103 `#define` lines and 448 comment lines; it has no functions, structs, enums, executable statements, or local include directives.

The chunk starts in the middle of `BIF_CFG_DEV1_EPF1_2_PCIE_ACS_CAP` mask definitions, then covers the end of EPF1 ACS/ARI fields, a large complete `BIF_CFG_DEV1_EPF2_2_*` PCI configuration and PCIe capability field set, PF1 indirect/system/BIF/GDC fields, and a second unprefixed alias set for the same kinds of PF1/RCC endpoint/downstream PCIe fields. It ends at `PCIEP_STRAP_MISC__STRAP_MULTI_FUNC_EN__SHIFT`; the matching mask appears on the next source line outside this chunk.

## APIs And Data Defined

- The public API surface is macro-only: each register field has a `__SHIFT` constant and usually a corresponding `_MASK` constant. Consumers combine these with register read/write helpers to isolate or update bitfields.
- The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Register prefixes encode the decoded address block or function, for example `BIF_CFG_DEV1_EPF2_2_*`, `BIF_BX_PF1_*`, `RCC_EP_DEV0_2_*`, and unprefixed aliases such as `EP_PCIE_TX_CNTL`.
- Lines 114825-114868 finish EPF1 PCIe ACS and ARI capability/control fields: ACS source validation, translation blocking, P2P redirect/egress, direct translated P2P, ARI function group capability/control, and next function number.
- Lines 114871-115786 define `nbio_nbif0_bif_cfg_dev1_epf2_bifcfgdecp` fields for PCI config space and PCIe extended capabilities on device 1 EPF2. Visible groups include vendor/device/class IDs, command/status, BARs, adapter IDs, power management, PCIe capability/device/link controls, MSI/MSI-X, SATA capability, vendor-specific capability, AER uncorrectable/correctable status/mask/severity, AER header/TLP prefix logs, resizable BAR controls, power budget, dynamic power allocation, ACS, and ARI.
- Lines 115787-115968 define PF1 indirect and system decode fields, including `BIF_BX_PF1_MM_INDEX`, `MM_DATA`, `PCIE_INDEX`, SBIOS/BIOS scratch registers, RLC/VCE/UVD interrupt controls, GFX MMIO register CAM address/remap pairs, CAM enable bits, and completion-response programming fields.
- Lines 115969-115976 define `SYSHUB_MMREG_IND0_*` index/data fields for indirect syshub MMREG access.
- Lines 115978-117135 cover RCC strap and endpoint/downstream PCIe field definitions in both prefixed and unprefixed forms. These include strap identity bits, endpoint control/error/interrupt/status fields, LTR control fields, DPA power allocation/state fields, requester ID fields, RX/TX policy bits, downstream hidden-register decode enables, downstream error controls, link-speed straps, and multi-function strap enable.
- Lines 116278-116862 expose PF1 BIF control, reset, interrupt, clock request pad, feature, doorbell, BACO, VDDGFX, HDP flush, ring buffer, GPUIOV size, mailbox, and VM/HV mailbox fields.
- Lines 116865-116924 expose GDC1 fields for SDP port control, SHUB request handling, doorbell ranges for SDMA/IH/MMSCH, ATDMA arbitration, doorbell fence enable, S2A 64-bit doorbell support disable bits, and GDC power-gating reset selection.

## Control Flow

There is no direct runtime control flow in this chunk. The macros affect control flow indirectly when driver code reads a register, masks or shifts a bitfield, branches on the decoded value, or writes a modified field back.

Typical consuming flow:

1. A source file includes `nbio_7_0_sh_mask.h` alongside the matching NBIO offset header.
2. Code reads a register through helpers such as `RREG32_SOC15`, `RREG32_PCIE`, or related NBIO accessors.
3. The field value is decoded with `FIELD_MASK` and `FIELD__SHIFT`, or a bit is cleared/set with the mask.
4. Updated values are written back through `WREG32_SOC15`, `WREG32_PCIE`, or equivalent helpers.

The most visible runtime decisions enabled by this chunk are PCIe power-management policy, LTR behavior, AER error reporting and masking, FLR/reset handling, interrupt generation/acknowledgement, doorbell routing, HDP flush completion polling, mailbox handshakes, and link training/speed configuration.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to access hardware state in NBIO/BIF/RCC/GDC registers. Incorrect constants can alter PCI configuration state, endpoint/downstream PCIe state, interrupt state, doorbell apertures, ring buffer pointers, mailbox validity/ack bits, BACO timing, VDDGFX address windows, and HDP flush request/done state.
- The AER fields in `BIF_CFG_DEV1_EPF2_2_PCIE_UNCORR_ERR_*`, `*_CORR_ERR_*`, `EP_PCIE_ERR_CNTL`, and `PCIE_ERR_CNTL` gate whether errors are recorded, masked, treated as severe, or reported immediately.
- The FLR/reset-related fields (`INITIATE_FLR`, `FLR_CAPABLE`, `FLR_EXTEND_MODE`, `FLR_*_PEND_CHK_DIS`, `FLR_TWICE_EN`, `RESET_ON_VFENABLE_LOW_EN`) are sensitive because they influence function-level reset sequencing and pending-transaction checks.
- Doorbell fields span global and per-engine routing: PF1 doorbell control, interrupt control, global aperture lower/upper pairs, selected-ring GPA aperture base/control, GDC1 doorbell ranges, and doorbell fence support.
- HDP flush state is represented as paired request/done bitmaps for CP0-CP9 and SDMA0-SDMA1. Consumers likely set request bits and poll matching done bits.
- Mailbox fields define four transmit and four receive data dwords plus valid/ack control bits and interrupt enables; the VM/HV mailbox packs small transmit/receive data fields and valid/ack bits into one register.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c` includes this header directly for NBIO 7.0 logic.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c` includes this header as part of SoC15 register support.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h` includes this header for SMU10/powerplay register field constants.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`, supplies the register addresses; this chunk supplies only the bit positions and masks.
- Runtime access depends on AMDGPU register helpers and macro layers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE`, `WREG32_PCIE`, and generated `reg*`/`mm*` offset names from neighboring headers.
- Similar NBIF/NBIO versions share field names, especially `EP_PCIE_TX_LTR_CNTL` masks used by other NBIO implementations. Cross-version similarity is useful for orientation but is not proof that values are interchangeable.

## Risks And Invariants

- The core invariant is exact bitfield fidelity. A wrong mask or shift can silently set or decode the wrong hardware bit while still compiling.
- Shift/mask pairs must remain synchronized. Most fields in the chunk have both, but the requested line range ends after `PCIEP_STRAP_MISC__STRAP_MULTI_FUNC_EN__SHIFT` and before its mask.
- Some register names appear in both fully prefixed and unprefixed forms. These are likely aliases for different decode paths or generated naming contexts; collapsing them during cleanup would break token-pasting consumers or code that expects one spelling.
- Many fields are write-sensitive control bits rather than passive status bits: error-reporting disables, hidden-register decode enables, reset enables, doorbell aperture controls, interrupt enables, and LTR/PM policy bits require hardware-sequencing awareness outside this header.
- AER and PCIe capability fields mirror PCIe architectural layouts. Local edits that make masks overlap, leave holes incorrectly, or change reserved masks can alter OS-visible PCI capability behavior.
- Full-width masks such as `0xFFFFFFFFL` are intentional for scratch/data/log registers and should not be treated as suspicious.
- Doorbell aperture and selected-ring GPA fields include address/size/mode masks; misuse can expose or block MMIO doorbell ranges for PF/VF paths.
- HDP flush request/done fields are paired by engine bit position. Any mismatch between request and done bit definitions could cause waits to complete too early or time out.

## Unresolved Cross-Chunk References

- Lines before 114825 contain the beginning of `BIF_CFG_DEV1_EPF1_2_PCIE_ACS_CAP`, including its comment and shift definitions; this chunk only sees the final masks.
- Line 117412 contains `PCIEP_STRAP_MISC__STRAP_MULTI_FUNC_EN_MASK`, the mask partner for the final shift defined in this requested range.
- Lines after 117412 continue into `LTR_MSG_INFO_FROM_EP` and `nbio_nbif0_rcc_dev0_BIFPFVFDEC1`, so the downstream RCC/PF/VF decode section is incomplete here.
- Absolute register addresses and base-index choices are outside this chunk in the matching NBIO 7.0 offset header.
- The actual call sites that sequence reset, BACO, doorbell, mailbox, AER, and LTR programming are outside this generated header; this chunk only exposes the field vocabulary they use.
