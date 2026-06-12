# Chunk Research: chunk_1bb67fcd3587_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 7358-9787

## Scope

This chunk is a generated-style AMD NBIO 7.2.0 register-offset header slice. It contains C preprocessor constants only: no functions, structs, enums, conditionals, storage, or executable statements are defined in this range.

The API surface is `#define reg... <offset>` macros plus one `#define reg..._BASE_IDX 5` companion for every visible register macro. The requested span contains 2,402 `reg*` macro lines: 1,201 register-offset names and 1,201 matching base-index names. All visible base-index values are `5`.

The range starts in the middle of a previous address block at `regBIFC_PCIEFUNC_CNTL` and then covers whole or partial blocks for NBIF reset, RAS, SION, and PCIe configuration space for device 0 endpoint functions EPF0 through part of EPF3.

## APIs And Data Defined

The exported compile-time namespace maps AMDGPU/NBIO symbolic register names to register offsets. Consumers normally combine these offsets and `*_BASE_IDX` values with SOC15/NBIO register helpers and sibling shift/mask definitions.

Visible address-block regions:

- Lines 7358-7521 continue the prior block, with 81 register offsets from `regBIFC_PCIEFUNC_CNTL` at `0xe82a` through `regBIFC_EARLY_WAKEUP_CNTL` at `0xe8d2`. This tail covers BIFC PCIe function control, PASID check/status, SDP controls, ATHUB activity, BIFC performance counters, NBIF program/slave/power-gating controls, SMN master controls, sel-fring controls, GMI WRR weights, power-break request, atomic/PASID/DMA error logs, OBFF/urgent interrupt/endpoint pending controls, virtual-wire controls, LCLK clock/deep-sleep controls, SHUB timeout detection, SDP/SST pool-credit allocations, hysteresis, BDF controls, and early wakeup.
- Lines 7522-7710 define `nbio_nbif0_bif_rst_bif_rst_regblk` at base address `0x10100000`, with 93 register offsets from `regHARD_RST_CTRL` at `0xe000` through `regBIF_PORT2_DSTATE_VALUE` at `0xe232`. This block covers global/self reset controls, graphics/VPU reset, reset miscellaneous controls, FLR reset controls for DEV0/DEV1/DEV2 PF0-PF7, reset/power/D-state interrupt status and masks, PF FLR reset trigger, per-function D-state values, D3hot-to-D0 reset controls, and per-port D-state values.
- Lines 7712-7738 define `nbio_nbif0_bif_ras_bif_ras_regblk` at base address `0x10100000`, with 12 register offsets from `regBIFL_RAS_CENTRAL_CNTL` at `0xe400` through `regBIFL_RAS_VWR_FROM_IOHUB` at `0xe7ff`. This is the BIF RAS control/status surface, including central status/control, four leaf control/status pairs, RAS interrupt handling control, and virtual-wire reporting from IOHUB.
- Lines 7740-7866 define `nbio_nbif0_nbif_sion_SIONDEC` at base address `0x10100000`, with 62 register offsets from `regSION_CL0_RdRsp_BurstTarget_REG0` at `0xe900` through `regSION_CNTL_REG1` at `0xe93d`. The block is a regular SION fabric/QoS map for client groups `CL0`, `CL1`, and `CL2`, including read/write response and request burst targets, time slots, request/data/read-response/write-response pool-credit allocation, plus global `SION_CNTL_REG0/1`.
- Lines 7868-8572 define `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` at base address `0x10140000`, with 351 register offsets from `regBIF_CFG_DEV0_EPF0_0_VENDOR_ID` at `0x10000` through `regBIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW8` at `0x1019c`. This is the largest visible PCIe config-space endpoint-function block and includes conventional PCI header registers, power management, PCIe capabilities, MSI/MSI-X, vendor-specific capability, VC, device serial number, AER, BAR and power-budget capabilities, DPA, secondary PCIe, lane equalization, ATS/PRI/PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data-link feature, 16GT PHY/link/lane controls, lane margining, VF resizable BARs, and GPUIOV scheduling/mailbox/framebuffer allocation registers.
- Lines 8574-9278 define `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` at base address `0x10141000`, with 351 register offsets from `regBIF_CFG_DEV0_EPF1_0_VENDOR_ID` at `0x10400` through `regBIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW8` at `0x1059c`. Its register set mirrors EPF0 with an offset window shifted by `0x400`.
- Lines 9280-9660 define `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` at base address `0x10142000`, with 189 register offsets from `regBIF_CFG_DEV0_EPF2_0_VENDOR_ID` at `0x10800` through `regBIF_CFG_DEV0_EPF2_0_PCIE_TPH_ST_TABLE_63` at `0x108fe`. This endpoint-function block has the standard PCI header, PM/PCIe/MSI/MSI-X, vendor-specific, AER, BAR, power-budget, DPA, ACS, PASID, ARI, TPH requester, and TPH steering table macros visible here, but lacks the later GPUIOV/16GT/lane-margining/VF-resize surface visible for EPF0/EPF1 in this chunk.
- Lines 9662-9787 start `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` at base address `0x10143000`, with 62 register offsets from `regBIF_CFG_DEV0_EPF3_0_VENDOR_ID` at `0x10c00` through `regBIF_CFG_DEV0_EPF3_0_MSIX_MSG_CNTL` at `0x10c30`. The chunk cuts this block shortly after the MSI-X capability header.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map order:

1. Finish a BIFC/NBIF miscellaneous control and status block that began before line 7358.
2. Emit NBIF reset and D-state control offsets.
3. Emit BIF RAS offsets.
4. Emit SION client/QoS offsets.
5. Emit PCIe configuration-space offsets for DEV0 EPF0, then EPF1, then EPF2, then the beginning of EPF3.

Any runtime sequencing, such as reset handling, FLR handling, PCIe capability programming, error reporting, virtualization setup, or register polling, lives in C consumers outside this header. This file only supplies numeric offsets and base indices.

## State And Data Effects

This header slice has no direct state effects. It does not read or write MMIO, access SMN, allocate memory, mutate driver objects, take locks, or issue barriers.

The constants indirectly identify hardware state surfaces. If used by driver code, they can address reset controls, D-state tracking, RAS status, fabric credit/QoS settings, PCIe config capability registers, AER logs, MSI/MSI-X controls, SR-IOV/GPUIOV virtualization controls, PASID/ATS/PRI-related capabilities, and PCIe link/lane training features.

Several symbolic names intentionally share the same offset because they represent different fields within the same 32-bit register. Examples include `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, MSI address/data/mask variants, DPA status/control, ACS/PASID/ARI cap/control pairs, lane equalization pairs, lane margining control/status pairs, and many TPH steering-table pairs. Consumers must apply the appropriate bit masks and shifts from the companion `nbio_7_2_0_sh_mask.h` header when touching a field.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes `nbio/nbio_7_2_0_offset.h` and is the primary NBIO 7.2 C consumer.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` also include this offset header for display resource code paths on ASICs using this NBIO version.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h` is the sibling field-definition header for masks/shifts that interpret the offsets defined here.
- Higher-level register access is expected to use AMDGPU/SOC15 helpers such as `RREG32_SOC15`, `WREG32_SOC15`, and field helper macros from surrounding AMDGPU headers. This chunk itself invokes none of them.
- Neighbor generated NBIO offset headers such as `nbio_7_7_0_offset.h` and `nbio_7_9_0_offset.h` contain similar register families, but their base-index values and visible register sets can differ. This file is the NBIO 7.2.0 contract.

## Risks And Invariants

- Every visible register offset has a matching `*_BASE_IDX` macro, and every visible base index is `5`. A missing or changed base index would break SOC15-style register resolution even if the offset number still compiled.
- The chunk starts and ends mid-block. Lines 7358-7521 need the previous chunk for the owning address-block comment, and the EPF3 config block continues after line 9787.
- EPF0 and EPF1 are structurally symmetric in this span and appear offset by `0x400`. Generated drift between corresponding EPF0/EPF1 names could silently misaddress virtualization, PCIe capability, or lane-training registers.
- EPF2 is intentionally smaller in this visible span than EPF0/EPF1. Consumers must not assume GPUIOV, SR-IOV, 16GT, lane-margining, or VF-resize macros exist for every endpoint function just because they exist for EPF0/EPF1.
- Many PCI config macros alias the same offset. Treating aliases as separate registers instead of separate fields can cause read-modify-write bugs or clobber unrelated fields.
- Reset, FLR, D3hot-to-D0, interrupt status, RAS status, AER status, MSI/MSI-X, and mailbox/status-style registers may have side effects or write-one-to-clear semantics defined by hardware, not by this offset header. Offset availability does not imply that arbitrary writes are safe.
- The BIFC, RAS, SION, and PCIe config names are generated hardware ABI. Renaming or normalizing capitalization, endpoint prefixes, client indexes, or GPUIOV schedule suffixes would break consumers that include these exact macro names.
- Cross-generation comparison is risky: NBIO 7.9.0, for example, uses different base-index values for similar-looking registers. Same symbolic suffixes across ASIC versions are not interchangeable.

## Unresolved Cross-Chunk References

- The address-block comment and earlier registers for the block containing lines 7358-7521 are before this chunk. The previous chunk is needed to name that block and assess its full register range.
- The EPF3 PCIe configuration block continues after line 9787, including the remaining MSI-X registers and later PCIe capability/AER/BAR/TPH or virtualization-related entries if generated for this function.
- Field meanings, bit positions, access types, and side-effect rules are not present in this offset header and must be resolved through `nbio_7_2_0_sh_mask.h` plus hardware metadata or driver code.
- Runtime users in `nbio_v7_2.c` and DC resource files determine which of these offsets are actively read or written; this chunk does not reveal those call paths.
- The complete generated file is needed to compare all NBIF blocks and all endpoint functions for full symmetry, missing functions, or intentional ASIC-specific omissions.
