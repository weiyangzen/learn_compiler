# Chunk Research: chunk_5b208574c9a3_0056

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 133681-136126

## Scope

This chunk is a middle slice of the generated NBIO 7.2.0 shift/mask header. It defines C preprocessor constants for register bit fields in AMD NBIO PCIe/SR-IOV/GPU IOV configuration space. The range is data-only: it contains no functions, structs, enums, inline helpers, or executable statements.

The chunk starts inside the `BIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_INTR_ENABLE` register, with only the `HVVM_MAILBOX_RCV_VALID_INTR_EN_MASK` line visible from that previous group. It then covers the rest of the visible EPF0 GPUIOV field definitions, transitions at line 134157 to `addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, and covers a large portion of EPF1 PCI configuration and extended capability fields. It ends mid-register inside `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_INTR_ENABLE`, after the `VCE_CMD_COMPLETE_INTR_EN__SHIFT` definition and before the rest of that register's shift and mask macros.

## APIs And Data Defined

- The public API surface is a set of generated `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants give the bit position for a field. `MASK` constants give the field bitmask, usually with an `L` suffix.
- The macros are consumed together with generated NBIO offset headers and register access helpers. This chunk supplies field extraction/update metadata, not register addresses.
- Lines 133681-136126 contain 2,446 source lines and 2,092 `#define` directives.

Major visible EPF0 GPUIOV groups include:

- GPUIOV interrupt status for GFX, UVD, UVD1, VCE, and HVVM mailbox events. The status bits mirror command-complete, hang self-recovered, hang-needs-FLR, VM-busy-transition, mailbox transmit-ack, and mailbox receive-valid signals.
- GPUIOV reset control with `SOFT_PF_FLR`.
- HVVM mailbox DW0-DW2. DW0 carries selected VF index, transmit message data/valid, receive message data, and receive ack. DW1 encodes transmit-ack and receive-valid bits for VF0-VF15. DW2 encodes the same for VF16-VF30 plus PF transmit-ack and receive-valid.
- GPUIOV context, total framebuffer, offsets, region selection, and P2P-over-XGMI enable fields.
- Per-VF framebuffer assignment registers for VF0 through VF30, each exposing `VF*_FB_OFFSET` and `VF*_FB_SIZE` fields.
- Scheduler dwords for UVD, VCE, GFX, and UVD1. Each scheduler block has DW0-DW8 fields represented here as full-width `VF_SELECT` masks.

Major visible EPF1 groups include:

- Standard PCI configuration fields: vendor/device ID, command/status, revision/interface/class codes, cache line, latency, header, BIST, BAR1-BAR6, ROM BAR, capability pointer, interrupt line/pin, and adapter/vendor capability fields.
- Power management capability and status/control fields, including PME support, D-state state, data select/scale, PME enable/status, and bus-power-clock control bits.
- PCIe capability, device capability/control/status, link capability/control/status, and PCIe capability 2/control 2/status 2/link 2 fields.
- MSI and MSI-X capability fields, including message control, address/data, mask/pending, table, and PBA metadata.
- PCIe vendor-specific, virtual channel, device serial number, advanced error reporting, header log, and TLP prefix log fields.
- Resizable BAR fields for PF BAR1-BAR6 and VF BAR1-BAR6.
- Power budget, dynamic power allocation, secondary PCIe capability, lane equalization, ACS, ATS, page request, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data link feature, PCIe 16GT PHY, and PCIe lane margining fields.
- EPF1 GPUIOV enhanced capability/header/SR-IOV-shadow fields and the beginning of its GPUIOV interrupt-enable bit definitions.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is compile-time macro expansion by code that reads, writes, or modifies NBIO registers.

Typical consuming flow:

1. An NBIO implementation includes `nbio_7_2_0_sh_mask.h` with the matching NBIO offset header.
2. Register helper macros paste a register and field name into the generated `__SHIFT` and `MASK` constants.
3. The helper reads a register value, isolates a field with the mask and shift, or updates a field by clearing the mask and inserting a shifted value.
4. The resulting value is written back through MMIO/SMN/PCI configuration register access paths.

Incorrect constants in this chunk can therefore change runtime behavior indirectly by making otherwise-correct driver code test, set, clear, or preserve the wrong bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state fields in NBIO PCIe configuration and GPUIOV registers.
- State affected by consumers includes GPUIOV interrupt enable/status handling, PF/VF mailbox handshakes, PF function-level reset control, VF framebuffer partitioning, per-engine scheduler selection, PCI command/status bits, PCIe link and device capability state, MSI/MSI-X programming, AER status/masks/severity, ACS/ATS/PASID/page-request controls, SR-IOV VF enumeration and BAR sizing, PCIe 16GT/link margining state, and EPF1 GPUIOV enable/shadow state.
- Many visible fields are status or capability bits that consumers should read or report. Others are control fields that consumers may write, including command bits, interrupt enables, reset bits, SR-IOV controls, ACS/ATS/PASID controls, BAR sizing controls, and mailbox acknowledgements.
- Several field layouts repeat by instance: VF mailbox bits advance by two bits per VF, VF framebuffer fields repeat for VF0-VF30, PCIe lane equalization and margining fields repeat for lanes 0-15, and BAR/VF-BAR capability-control pairs repeat for BAR1-BAR6.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes this header directly.
- The matching offset/address definitions are in the NBIO 7.2.0 offset header for the same generated register namespace. This chunk only supplies masks and shifts.
- Related generated default-value headers, such as NBIO default headers, define reset/default values for similar register names; those defaults are outside this chunk.
- Runtime access depends on AMDGPU NBIO, SMN, PCI configuration, and register helper code that combines register offsets with these field constants.
- The visible PCIe fields also depend on PCIe architectural semantics outside this file: SR-IOV, MSI/MSI-X, AER, ACS, ATS, PASID, DPA, LTR, ARI, TPH, DLF, 16GT PHY, margining, and resizable BAR behavior are defined by the hardware/PCIe contract, while this header only encodes bit positions and masks for this ASIC.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Any changed shift or mask can silently alter the wrong hardware bit while preserving compilation.
- `__SHIFT` and `MASK` macros must remain paired by exact generated name. Token-pasting helpers depend on the register and field spelling, including EPF instance, lane number, VF number, BAR number, and status/control suffix.
- The requested range starts mid-register. A chunk-local validator will see the final EPF0 GPUIOV interrupt-enable mask without the corresponding visible shift or earlier masks from the same register.
- The requested range ends mid-register. The EPF1 GPUIOV interrupt-enable group has visible shift macros only through `VCE_CMD_COMPLETE_INTR_EN__SHIFT`; later shifts and masks are outside this chunk.
- Repeated field patterns must not be collapsed manually. Similar-looking VF, lane, BAR, scheduler, and error-reporting macros encode distinct hardware fields.
- Full-width masks such as scheduler `VF_SELECT_MASK 0xFFFFFFFFL` are intentional data fields, not missing subfield decompositions.
- Some masks are narrower than 32 bits because the corresponding register field is part of PCI configuration layout rather than an ordinary 32-bit MMIO field. Width changes can break PCI config-space behavior.
- This generated header is not a standalone semantic source of truth for write safety. Some fields are read-only capability/status bits, some are write-one-to-clear style status bits, and some are writable controls; the macro names alone do not fully encode those access rules.

## Unresolved Cross-Chunk References

- Lines before 133681 contain the beginning of `BIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_INTR_ENABLE`, including its register comment, earlier shift definitions, and earlier masks.
- Lines after 136126 contain the remainder of `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_INTR_ENABLE`, likely including the remaining VCE/HVVM interrupt-enable shifts and all masks for that EPF1 register.
- Offset macros for the registers named here are outside this chunk; absolute register addresses cannot be resolved from this report alone.
- Runtime readers/writers and access-type rules are outside this generated field header, mainly in AMDGPU NBIO and PCI/SR-IOV handling code.
- Hardware-generator provenance is not visible here, so the source database that justifies field ordering, reserved gaps, repeated patterns, and access permissions remains external.
