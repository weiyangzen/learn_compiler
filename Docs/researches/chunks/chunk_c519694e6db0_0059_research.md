# Chunk Research: chunk_c519694e6db0_0059

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 140179-142644

## Scope

This chunk is part of a generated AMD NBIO 7.7.0 register field header. It contains C preprocessor constants for bit shifts and masks; it does not define functions, structs, executable logic, or storage. The visible range begins mid-table in the `BIF_CFG_DEV0_EPF0_1` GPUIOV vendor-specific capability area, covers a complete `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` address block, and then starts the next `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` block through the `PCIE_UNCORR_ERR_STATUS` comment.

## APIs And Macro Surface

The public API exposed by this slice is the set of `#define` names consumed by register access code. Each register field is represented by a `...__FIELD__SHIFT` constant and a matching `...__FIELD_MASK` constant. These macros are intended to be paired with register addresses from the matching `nbio_7_7_0_offset.h` header and with common AMDGPU bitfield helpers.

At the start, lines 140179-140214 finish part of the EPF0 GPUIOV vendor-specific header layout:

- `BIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_VCESCH_DW6` through `DW8`
- `BIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_GFXSCH_DW0` through `DW8`

All of these expose a single full-width `DWn` field at shift `0x0` with mask `0xFFFFFFFFL`.

Lines 140217-142057 define the EPF1 PCIe configuration/capability field macros. The visible register groups include:

- Standard PCI config header fields: vendor/device IDs, command, status, revision, class, cache line, latency, header type, BIST, BAR1-BAR6, CardBus CIS pointer, subsystem adapter IDs, ROM BAR, interrupt line/pin, min grant, and max latency.
- Conventional capability list entries: vendor capability, power-management capability/status-control, PCIe capability, MSI, and MSI-X.
- PCIe device/link capability and control/status registers: `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus PCIe 2.0-style `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI/MSI-X programming fields: MSI enable/multiple-message controls, 32-bit and 64-bit message address/data fields, mask and pending fields, MSI-X table/PBA BIR and offsets.
- Extended capability headers and payloads: vendor-specific extended capability, device serial number, AER, resizable BAR, power budgeting, dynamic power allocation, secondary PCIe, ACS, ATS, PRI/page-request, PASID, multicast, LTR, ARI, SR-IOV, data-link feature, 16 GT/s PHY, margining, and VF resizable BAR.

Lines 142060-142644 begin the EPF2 PCIe config block. This chunk includes EPF2 standard header fields, PM capability fields, USB-related `SBRN`, `FLADJ`, and `DBESL_DBESLD`, PCIe device/link capability fields, MSI/MSI-X fields, SATA capability/IDP fields, vendor-specific extended capability fields, and the AER extended capability header. The range ends at the comment for `BIF_CFG_DEV0_EPF2_1_PCIE_UNCORR_ERR_STATUS`; the actual EPF2 uncorrectable error status shift/mask definitions continue in the next chunk.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor emits constants only. Runtime behavior is determined by other AMDGPU NBIO code that includes this header and uses the constants to compose, extract, or test register bitfields.

The logical ordering is still important: macros are grouped in hardware register order and capability-list order. For example, the EPF1 block proceeds from conventional PCI config header fields into PM/PCIe/MSI/MSI-X capabilities, then into PCIe extended capabilities and SR-IOV/VF capability fields. Code that walks PCIe capabilities or programs virtualization features depends on the matching address and field definitions being aligned across generated offset and shift/mask headers.

## State Model

The state represented here is hardware configuration and status state, not C state. Major state categories visible in the chunk are:

- PCI command/status state: I/O, memory, bus master, SERR, interrupt disable, error flags, and capability-list presence.
- BAR and ROM address state: six physical-function BAR fields and the expansion ROM base field for EPF1 and EPF2.
- PCIe link/device state: max payload/read request sizing, relaxed ordering, no-snoop, extended tags, phantom functions, link speed/width, ASPM, link training, slot clock, equalization, de-emphasis, and retrain-related status bits.
- Interrupt state: MSI/MSI-X enablement, vector count encoding, 64-bit MSI data/address support, per-vector masking, mask/pending bitmaps, MSI-X table and PBA locations.
- Error-reporting state: EPF1 AER uncorrectable/correctable status, masks, severity, header logs, TLP prefix logs, ECRC controls, and first-error pointers.
- Virtualization and isolation state: ACS, ATS, PRI/page-request, PASID, ARI, SR-IOV PF/VF counts and VF BARs, VF migration state array offset, and VF resizable BAR control.
- Link diagnostics and tuning state: secondary PCIe link control, lane error status, 16 GT/s parity/equalization fields, and per-lane margining control/status for lanes 0-15.
- Power and latency state: PM status/control, LTR capability, power budget entries, dynamic power allocation capability/status/control, and DPA per-substate allocation fields.

## Dependencies

This header is included by `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`. The macros in this chunk also depend structurally on the matching NBIO 7.7.0 offset definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; the shift/mask names alone do not identify register addresses.

The naming and bit layouts mirror PCI/PCIe architectural definitions for config space, extended capabilities, AER, MSI/MSI-X, ACS, ATS, PRI, PASID, ARI, SR-IOV, LTR, DPA, data-link feature, 16 GT/s PHY, margining, and resizable BAR capability blocks. Consumers are expected to understand the access width and side effects of the underlying PCI config or memory-mapped register path.

## Risks

- Because this is generated hardware-definition material, manual edits are high risk. A one-bit shift or mask error can silently misprogram PCIe capabilities, interrupts, SR-IOV, ATS/PASID, or error reporting.
- This chunk contains repeated, similarly named EPF1 and EPF2 fields. Copy/paste or search/replace mistakes can easily target the wrong endpoint function prefix.
- Several fields represent write-one-to-clear or hardware-latched status in PCIe/AER-style registers. The header does not encode access semantics, so call sites must know whether reads, writes, and read-modify-write sequences are safe.
- Full-width `0xFFFFFFFFL` masks rely on expected integer widths and unsigned behavior in downstream use. Existing AMDGPU helpers usually handle this pattern, but ad hoc signed arithmetic would be risky.
- The chunk begins and ends inside larger logical tables. Treating this range as complete for EPF0 GPUIOV or EPF2 AER would omit adjacent fields.

## Unresolved Cross-Chunk References

- EPF0 GPUIOV VCESCH `DW0-DW5`, UVDSCH fields, and surrounding vendor-specific capability headers precede line 140179.
- EPF1 address definitions live outside this file in the offset header; this chunk supplies only field shifts and masks.
- EPF2 continues after line 142644 with the actual `BIF_CFG_DEV0_EPF2_1_PCIE_UNCORR_ERR_STATUS` field definitions and the rest of the EPF2 AER/extended capability layout.
- Any generated defaults for NBIO 7.7.0 are not visible in this chunk; only shift/mask definitions are present here.
