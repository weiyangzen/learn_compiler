# Chunk Research: chunk_6a1b12d6a6b5_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 4915-7397

## Scope

This chunk is a generated AMD NBIO 7.7.0 register field shift/mask header slice. It contains preprocessor constants only: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros grouped by `//REGISTER` comments, plus one visible address-block comment at the start of the EPF1 configuration block. There are no C functions, structs, enums, executable statements, local variables, or runtime branches.

The requested range contains 2,105 `#define` lines and 376 comment lines. It starts at the complete `BIF_CFG_DEV0_EPF0_PCIE_LANE_14_EQUALIZATION_CNTL` group, after earlier EPF0 lane equalization groups defined in the previous chunk, and ends inside `BIF_CFG_DEV0_EPF1_LANE_5_EQUALIZATION_CNTL_16GT`: the DSP 16GT TX preset mask is visible, but the corresponding USP 16GT TX preset mask at line 7398 is outside this range.

## APIs and Macro Surface

The API surface is the generated macro namespace consumed by AMDGPU/NBIO PCIe register access code. Each field is exposed as:

- `REGISTER__FIELD__SHIFT`: bit position for the field.
- `REGISTER__FIELD_MASK`: pre-shifted bit mask for extracting or updating the field.

These macros are not self-sufficient register addresses. They must be paired with matching NBIO 7.7.0 offset/address macros and the driver's MMIO or PCI configuration access helpers.

Major macro groups in this chunk:

- Lines 4915-4932: tail of EPF0 PCIe 8GT lane equalization for lanes 14-15, with downstream/upstream TX presets and RX preset hints.
- Lines 4933-5101: EPF0 enhanced capability blocks for ACS, ATS, Page Request Interface, PASID, multicast, LTR, and ARI. These expose capability-list headers, capability/status fields, and control enables.
- Lines 5123-5204: EPF0 SR-IOV capability/control/status and VF resource fields, including initial/total/active VF counts, function dependency link, first VF offset, stride, VF device ID, supported/system page size, six VF BAR base address fields, and VF migration state array offset.
- Lines 5205-5334: EPF0 Data Link Feature and PCIe 16GT capability groups, including local/remote DLF support, 16GT link status/equalization status, parity mismatch status, and 16GT lane equalization controls for lanes 0-15.
- Lines 5335-5716: EPF0 PCIe margining and VF resizable BAR groups, including margining port capability/status, per-lane margining control/status for lanes 0-15, and VF resizable BAR1-BAR6 capability/control fields.
- Lines 5717-5988: unprefixed GPUIOV vendor-specific extended capability fields, including VSEC header metadata, SR-IOV shadow state, reset control, HVVM mailbox words, GPUIOV context and framebuffer allocation per VF0-VF15, and scheduler DW registers for UVD, VCE, and GFX.
- Lines 5990-6505: start of address block `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, defining EPF1 standard PCI configuration, power management, PCIe capability, MSI/MSI-X, vendor-specific, serial number, and start of Advanced Error Reporting fields.
- Lines 6506-6727: EPF1 extended vendor-specific, device serial number, AER uncorrectable/correctable status-mask-severity, AER capability/control, header log, and TLP prefix log fields.
- Lines 6728-6885: EPF1 BAR enhanced capability, BAR1-BAR6 capability/control, power-budgeting, and Dynamic Power Allocation capability/status/control/substate allocation fields.
- Lines 6886-7046: EPF1 secondary PCIe extended capability and 8GT lane equalization fields, including link control 3, lane error status, and lanes 0-15 downstream/upstream TX presets and RX preset hints.
- Lines 7047-7236: EPF1 ACS, ATS, Page Request, PASID, multicast, LTR, and ARI groups, mirroring the EPF0 capability/control/status pattern under the EPF1 namespace.
- Lines 7237-7318: EPF1 SR-IOV capability/control/status and VF resource fields.
- Lines 7319-7397: EPF1 Data Link Feature and PCIe 16GT groups through the partial lane 5 equalization group.

## Control Flow

There is no C control flow in this chunk. The only ordering is generated declaration order, which reflects PCIe configuration-space layout and hardware capability chaining rather than executable behavior.

The generated structure is still important for consumers:

- The chunk completes EPF0 8GT lane equalization before enumerating EPF0 extended capabilities in PCIe capability order.
- EPF0 SR-IOV and VF resource fields are followed by data-link, 16GT equalization, margining, and VF resizable BAR definitions.
- A standalone GPUIOV vendor-specific capability area sits between EPF0 and EPF1 groups. Its mailbox, framebuffer, and scheduler fields are not prefixed with `BIF_CFG_DEV0_EPF0` or `EPF1`, so consumers must use the matching offset macros to know its exact configuration-space location.
- EPF1 starts at line 5990 with a visible address-block marker, then repeats standard PCI config, PCIe capability, MSI/MSI-X, AER, BAR, power, secondary PCIe, ACS/ATS/PRI/PASID/MC/LTR/ARI, SR-IOV, DLF, and 16GT groups.

Runtime control flow is external: AMDGPU code includes this header, selects the NBIO 7.7.0 register map for the ASIC, reads or writes a register, then uses these constants to pack, mask, test, or update fields.

## State and Data Semantics

The macros describe hardware-visible PCIe/NBIO register fields, not software-owned memory state. State categories visible in this chunk include:

- PCIe link training and equalization state: 8GT per-lane downstream/upstream presets and RX hints, 16GT link equalization completion/phase success/request bits, 16GT lane DSP/USP TX presets, and parity mismatch status.
- PCIe capability-chain metadata: repeated `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields for ACS, ATS, PRI, PASID, multicast, LTR, ARI, SR-IOV, DLF, PHY 16GT, margining, BAR, power-budgeting, DPA, secondary PCIe, AER, serial number, and vendor-specific capabilities.
- Isolation, translation, and virtualization controls: ACS redirect/forwarding/egress/direct-translated P2P bits, ATS enable/STU, page request enable/reset/status/capacity/allocation, PASID support/enable bits, and SR-IOV VF enable/migration/MSE/ARI hierarchy/ten-bit tag fields.
- Multicast and BAR resource state: multicast group/window/ECRC capability, multicast address/receive/block vectors, BAR capability/control fields, VF BAR base addresses, supported/system page sizes, VF offsets, stride, and device IDs.
- Error reporting and diagnostics: PCIe standard status, AER uncorrectable/correctable status, masks, severity, first-error pointer, ECRC controls, header logs, TLP prefix logs, lane error status, margining status, and data-link feature status.
- Power management state: PCI PM capability/status-control fields, LTR latency values/scales, power-budget data/select/capability fields, DPA capability/status/control, and DPA per-substate power allocations.
- Interrupt state: EPF1 MSI/MSI-X controls, message addresses/data, mask and pending bits, MSI-X table/PBA descriptors, plus standard command interrupt disable/status bits.
- GPUIOV virtualization state: SR-IOV shadow VF enable/count, software PF FLR, hypervisor-to-VM mailbox data/valid/ack fields, per-VF transmit-ack/receive-valid bits for VF0-VF15, context location/offset/size, total and per-VF framebuffer available/consumed fields, and UVD/VCE/GFX scheduler dword windows.

Most fields are low-width PCIe bitfields, but several groups intentionally expose full 32-bit payloads or vectors, such as outstanding page request capacity/allocation, multicast vectors, page-size masks, VF BAR base addresses, GPUIOV scheduler dwords, AER header/TLP prefix log words, and some vendor-specific registers.

## Dependencies

- The file-level include guard and surrounding generated header context are outside this chunk.
- These shift/mask definitions are normally paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`, which supplies the register offsets/addresses.
- Consumers depend on AMDGPU/NBIO register access helpers and bitfield update idioms that combine an address macro with these `__SHIFT` and `_MASK` constants.
- The semantic layout follows PCI/PCIe capability definitions for ACS, ATS, PRI, PASID, SR-IOV, MSI/MSI-X, AER, LTR, ARI, DLF, 16GT PHY, lane margining, resizable BAR, power budgeting, DPA, and secondary PCIe capabilities.
- The GPUIOV section depends on AMD-specific vendor capability definitions and virtualization management code; this chunk only exposes raw bit locations, not mailbox protocol meanings.

## Risks and Edge Cases

- The chunk boundaries split generated register groups. The first visible group begins at EPF0 lane 14, while lanes 0-13 are defined before line 4915. The final group ends before `BIF_CFG_DEV0_EPF1_LANE_5_EQUALIZATION_CNTL_16GT__LANE_5_USP_16GT_TX_PRESET_MASK`, so any complete lane 5 interpretation must include the next line.
- EPF0 and EPF1 groups have many nearly identical field names with only the endpoint-function prefix changed. Copying a macro between functions would silently target the wrong PCI function field layout when paired with a different offset.
- Several masks have repeated words such as `..._ERR_MASK__..._MASK_MASK`; this is generated naming for fields whose hardware field name includes `MASK`, not a typographical error.
- Some fields have reserved or sparse bit positions. Consumers should use the generated masks instead of deriving masks from adjacent shifts.
- The unprefixed `PCIE_VENDOR_SPECIFIC_*_GPUIOV` macros may be easier to confuse with generic PCIe vendor capabilities because their names do not encode EPF0/EPF1. Offset-header context is required before using them.
- Many fields represent control/status registers with write-one-to-clear, capability-read-only, or hardware-updated behavior in the PCIe specification. This header does not encode access type, reset value, side effects, or ordering requirements.

## Unresolved Cross-Chunk References

- Earlier EPF0 standard PCI configuration, PCIe capability, AER/BAR/power sections, and lane equalization controls through lane 13 are outside this chunk and needed for a full EPF0 report.
- The final EPF1 16GT lane equalization sequence continues after line 7397, beginning with the missing lane 5 USP TX preset mask and then lanes 6-15 plus later EPF1 capability groups.
- The matching offset header is required to map these field macros to concrete register addresses and base indices.
- Actual driver call sites that read/write these fields are not visible in this generated header slice, so access ordering, locking, and ASIC-specific policy remain cross-file concerns.
