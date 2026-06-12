# Chunk Research: chunk_acd4d875fe30_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 4971-7420

## Scope

This chunk is part of a generated AMDGPU NBIO 7.0 register field header. It exports C preprocessor constants only: every visible `#define` names either a field shift (`__SHIFT`) or a field mask (`_MASK`) for PCI/PCIe configuration-space registers. The constants are consumed as a compile-time API by register access helpers and driver code that combine this file with the matching offset header, especially `nbio_7_0_offset.h`, whose `cfgBIF_CFG_DEV0_*` register address macros share the same register names.

The chunk contains 2,106 macro definitions: 1,050 shift constants and 1,056 mask constants. There are no functions, structs, enums, inline helpers, runtime branches, or storage definitions in this line range.

## API Surface

The macro naming contract is the main API:

- `BIF_CFG_DEV0_EPF1_0_<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position of a field.
- `BIF_CFG_DEV0_EPF1_0_<REGISTER>__<FIELD>_MASK` gives the bit mask for that field.
- The same pattern is repeated for `BIF_CFG_DEV0_EPF2_0_*`.
- Comments of the form `//BIF_CFG_DEV0_EPF*_0_<REGISTER>` delimit logical registers, but they do not compile into symbols.

Visible EPF1 coverage starts mid-register with the trailing masks for `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP`, then continues through PCIe device/link control, MSI/MSI-X, vendor-specific capability, virtual-channel capability, AER, BAR sizing/control, power budget, DPA, secondary/link equalization, ACS/ATS/PASID/TPH/MC/LTR/ARI/SR-IOV, and a large AMD vendor-specific GPUIOV block.

Visible EPF2 coverage begins at `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` and includes standard PCI config header fields, power management capability fields, SATA capability/IDP fields, vendor-specific scratch fields, AER fields, BAR sizing/control, power budget, DPA, ACS, and the beginning of ARI control.

## Control Flow

There is no executable control flow in this chunk. The only "flow" is the generated register layout order:

1. Finish the EPF1 `DEVICE_CAP` field masks that began before this chunk.
2. Define EPF1 PCIe capability, interrupt, error-reporting, virtualization, and vendor-specific field constants.
3. Switch address block to EPF2 at line 6509.
4. Define EPF2 PCI header/capability fields and extended capabilities through the first mask of `PCIE_ARI_CNTL`.

Any runtime behavior is outside this header. Consumers decide when to read, write, set, clear, or decode fields using these constants.

## State And Register Domains

The constants describe hardware state, not C state. Important domains visible in this chunk include:

- PCIe device/link state: device control/status, link capability/control/status, completion timeout, LTR, OBFF, target link speed, equalization, and link bandwidth/status flags.
- Interrupt configuration: MSI and MSI-X capability list, message control, address/data, mask, pending, table, and PBA fields.
- Error state and policy: AER uncorrectable/correctable status, mask, severity, first-error pointer, ECRC controls, multiple-header recording, TLP prefix logging, and header log registers.
- Address/resource state: standard base address registers, enhanced BAR capability/control fields, SR-IOV VF base addresses, BAR sizing, and GPUIOV per-VF framebuffer size/offset fields.
- Virtualization and isolation: SR-IOV VF enable/control/status/counts, ACS, ATS, PASID, ARI, GPUIOV mailbox/interrupt/reset/context/framebuffer/scheduler fields.
- Power and latency: PCI power management, power budget, DPA substate allocation, LTR latency fields, and link power management fields.
- EPF2-specific SATA capability and IDP index/data fields appear in this chunk, implying EPF2 represents a function with SATA-related config-space capability layout.

The EPF1 GPUIOV area is the densest visible state group. It includes SR-IOV shadow fields, interrupt enable/status bits for GFX/UVD/VCE and HVVM mailbox events, soft PF FLR control, mailbox data/valid/ack fields, PF/VF mailbox status bits, context location/offset, total framebuffer accounting, per-VF framebuffer partitions for VF0-VF15, and scheduler DWORD windows for UVD, VCE, and GFX.

## Dependencies And Integration

This header depends only on the C preprocessor. It has no includes in this chunk and does not reference external types.

Practical use depends on companion generated register address headers. For example, `nbio_7_0_offset.h` defines offsets such as `cfgBIF_CFG_DEV0_EPF1_0_DEVICE_CNTL`, `cfgBIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`, and `cfgBIF_CFG_DEV0_EPF2_0_PCIE_ARI_CNTL`; this chunk provides the field masks and shifts for those same register names. Consumers typically combine address macros with these field macros through AMDGPU register read/write helpers.

The chunk also depends on generated naming stability across ASIC revisions. Similar symbols appear in other NBIO revision headers, but numeric offsets and supported fields can differ by generation. Code should include the revision-specific offset and mask headers selected for the target ASIC.

## Risks

- Boundary truncation: line 4971 starts in the middle of `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP`; the corresponding `MAX_PAYLOAD_SUPPORT_MASK` and all `DEVICE_CAP` shifts are in the previous chunk. Line 7420 ends before the remaining `BIF_CFG_DEV0_EPF2_0_PCIE_ARI_CNTL` masks.
- Mask/shift pairing is mechanical but fragile. A typo in either half can silently corrupt bitfield encode/decode operations at runtime.
- Many `_MASK_MASK` names are intentional consequences of registers whose field names end in `MASK`, such as AER mask registers. String-based tooling must not collapse those names.
- Several masks use high bits such as `0x80000000L` and full-width `0xFFFFFFFFL`. Consumer code should use unsigned-width arithmetic where needed to avoid sign-extension surprises on unusual compilation paths.
- This file exposes raw hardware contracts. Writing fields such as FLR, SR-IOV enable, ACS redirects, mailbox valid/ack, BAR sizing, error masks/severity, or GPUIOV reset can change device behavior immediately; the header itself provides no sequencing or locking.
- GPUIOV and SR-IOV fields imply coordination between PF, VF, hypervisor/host, and firmware-facing paths. Misuse can break VF isolation, framebuffer partitioning, or mailbox protocols.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the start of EPF1 config-space definitions, including the address-block marker for EPF1, EPF1 standard header fields, PCIe capability list/capability, and the missing start of `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP`.
- Next chunk is needed for the rest of `BIF_CFG_DEV0_EPF2_0_PCIE_ARI_CNTL` and subsequent EPF2 registers after line 7420.
- Whole-file research should reconcile this chunk with `nbio_7_0_offset.h` so every register field group here has a matching register offset and consumers can distinguish field masks from address constants.
- Any semantic interpretation of access permissions, reset values, write-one-to-clear behavior, or hardware side effects is not encoded in this chunk and must come from the register specification, surrounding generated headers, or driver code that uses these symbols.
