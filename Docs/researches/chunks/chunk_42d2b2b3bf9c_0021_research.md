# Chunk Research: chunk_42d2b2b3bf9c_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 48844-51310

## Scope

This chunk is part of a generated AMD NBIO 7.7.0 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, storage definitions, or executable control flow. The exported surface is a large set of `#define` names that encode bit positions (`__SHIFT`) and bit masks (`_MASK`) for NBIO/BIF PCI configuration registers.

The chunk defines or continues register-field macros for three adjacent PCI function areas:

- Tail of `BIF_CFG_DEV0_EPF0_0`, starting in the middle of lane 12 margining status and continuing through lanes 13-15, VF resizable BAR capability/control, and GPU IOV vendor-specific fields.
- Full visible `addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, covering PCI config header, power management, PCIe capabilities, MSI/MSI-X, AER, BAR, DPA, ACS/ATS/PASID/PRI-like page request, SR-IOV, 16GT PHY/equalization, lane margining, and VF resizable BAR registers.
- Beginning of `addressBlock: nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`, covering standard PCI config header fields through `BIF_CFG_DEV0_EPF2_0_PCIE_CAP`.

## APIs and Macro Families

The API exposed by this chunk is the macro namespace itself. Consumers include this header to build register field values or decode register values using names of the form:

- `BIF_CFG_DEV0_EPF*_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF*_0_<REGISTER>__<FIELD>_MASK`

Important visible groups:

- EPF0 lane margining status/control tail: `LANE_12_MARGINING_LANE_STATUS` begins before this chunk, then `LANE_13_MARGINING_LANE_CNTL/STATUS`, `LANE_14_MARGINING_LANE_CNTL/STATUS`, and `LANE_15_MARGINING_LANE_CNTL/STATUS`. Each lane uses receiver number, margin type, usage model, and margin payload fields.
- EPF0 VF resizable BAR capability/control: `PCIE_VF_RESIZE_BAR_ENH_CAP_LIST`, `PCIE_VF_RESIZE_BAR1_CAP/CNTL` through `BAR6_CAP/CNTL`. These define capability IDs, version/next pointers, supported sizes, VF BAR index, VF BAR total count, selected size, and upper supported-size bits.
- EPF0 GPUIOV vendor-specific capability: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_GPUIOV`, `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV`, SR-IOV shadow/reset control, HVVM mailbox words, context/total frame-buffer fields, per-VF frame-buffer registers for VF0-VF15, and scheduler data words for UVD, VCE, and GFX.
- EPF1 standard PCI config: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class/cache/latency/header/BIST, six base address registers, subsystem adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, max latency, vendor capability, and power management capability/status-control.
- EPF1 PCIe core capability blocks: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- EPF1 interrupt capabilities: MSI and MSI-X list/control, message address/data, mask, pending, table, and PBA fields.
- EPF1 advanced/error and extended capabilities: vendor-specific capability, device serial number, AER uncorrectable/correctable status/mask/severity, advanced error capability/control, header logs, TLP prefix logs, resizable BARs, power budget, dynamic power allocation, secondary PCIe capability, ACS, ATS, page request, PASID, multicast, LTR, ARI, SR-IOV, data-link feature, 16GT PHY, lane equalization, and lane margining.
- EPF2 partial PCI config: standard identity/command/status/header/base-address/power-management fields, `SBRN`, `FLADJ`, `DBESL_DBESLD`, `PCIE_CAP_LIST`, and the first PCIe capability fields.

## Control Flow

There is no runtime control flow in this chunk. Compilation-time behavior is limited to preprocessor symbol substitution. Any behavioral effect occurs only when driver code uses these macros to construct masks, shift values, or decode register reads.

The ordering in the file is hardware-register order rather than program order. Comments mark register blocks and address-block boundaries:

- `addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` starts at line 49257.
- `addressBlock: nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` starts at line 51100.

## State

This chunk declares no software state. It describes hardware state layout: each macro maps a named register field to a fixed bit position or mask. The relevant hardware-state domains are PCIe endpoint-function configuration, error reporting, virtualization/SR-IOV state, interrupt capability state, link training/status, per-lane equalization/margining status, and GPU IOV partition/mailbox/scheduler fields.

The macros are plain integer constants, mostly using hexadecimal literals with an `L` suffix for masks. Correctness depends on the field names, masks, and shifts staying synchronized with the NBIO 7.7.0 hardware register specification and with any matching register-offset header.

## Dependencies

Visible dependencies are implicit:

- The header depends on C preprocessor inclusion by AMDGPU/NBIO code or by generated register access helpers; it does not include other headers in this line range.
- The names are expected to pair with corresponding register-address or offset definitions elsewhere in the ASIC register headers, likely for the same `BIF_CFG_DEV0_EPF*_0_*` register names.
- Driver call sites typically combine `_MASK` and `__SHIFT` definitions with register read/modify/write helpers or field extraction/set helpers. This chunk alone does not show those helpers.
- Similar macro names appear in other NBIO generation headers for different hardware versions, indicating this namespace is generated per ASIC family and must not be mixed across incompatible NBIO versions.

## Risks and Edge Cases

- Boundary incompleteness: line 48844 starts in the middle of `BIF_CFG_DEV0_EPF0_0_LANE_12_MARGINING_LANE_STATUS`; the first field and the register comment are in the previous chunk. A merged report must join this with the previous chunk before claiming complete lane-12 coverage.
- Boundary incompleteness: line 51310 ends at `BIF_CFG_DEV0_EPF2_0_PCIE_CAP__INT_MESSAGE_NUM_MASK`; the next EPF2 PCIe capability fields continue in the following chunk.
- Hardware risk: these constants are hardware ABI data. A one-bit error in a mask or shift can write the wrong PCIe capability/control bit, potentially affecting bus mastering, memory access, FLR, MSI/MSI-X, AER reporting, SR-IOV/VF setup, ACS/ATS/PASID behavior, link control, or lane training/margining.
- Namespace risk: EPF0, EPF1, and EPF2 blocks contain repeated register concepts with only function-number differences. Manual edits or copy/paste changes can easily target the wrong endpoint-function prefix.
- Width risk: several fields use full-width masks such as `0xFFFFFFFFL`, while others use narrow byte/word masks. Consumer code should preserve register width assumptions and avoid sign/width truncation if values are promoted through signed types.
- Capability-chain risk: `CAP_ID`, `CAP_VER`, and `NEXT_PTR` definitions describe PCI/PCIe capability chains. Incorrect masks or shifts can break capability discovery or emulation for virtual functions.
- Virtualization risk: GPUIOV, SR-IOV, VF resizable BAR, per-VF frame-buffer, and mailbox fields are security-sensitive because they describe partitioning and host/guest communication surfaces.

## Unresolved Cross-Chunk References

- Previous chunk: completes the start of `BIF_CFG_DEV0_EPF0_0_LANE_12_MARGINING_LANE_STATUS` and likely earlier EPF0 margining lanes. This chunk begins after the receiver-number status shift for lane 12.
- Previous chunk: likely contains the earlier EPF0 PCIe capability and margining context needed to explain why only lanes 12-15 and later EPF0 virtualization blocks appear here.
- Following chunk: continues EPF2 after `BIF_CFG_DEV0_EPF2_0_PCIE_CAP`, likely with EPF2 device/link capability/control/status and other extended PCIe registers.
- Whole-file merge: should reconcile the repeated per-function structure across EPF0, EPF1, EPF2, and later endpoint-function blocks, and should connect these shift/mask macros to the matching offset header and AMDGPU register-access call sites.
