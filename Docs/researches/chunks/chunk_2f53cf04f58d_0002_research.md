# Chunk Research: chunk_2f53cf04f58d_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 2447-4912

## Scope

This chunk is a middle slice of the generated AMD NBIO 7.2.0 shift/mask register header. It provides C preprocessor constants for PCI/PCIe configuration-space bit fields. Each register field is represented by a `__SHIFT` macro and a matching `_MASK` macro, with one boundary carry-in line at the beginning.

The range contains 2,123 `#define` lines: 1,062 `__SHIFT` definitions and 1,061 `_MASK` definitions. There are no functions, structs, enums, runtime branches, loops, or storage definitions.

The chunk starts mid-register at the final mask for `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_STATUS`, then covers most of the `DEV1_RC` PCIe capability fields and a large prefix of the `DEV0_EPF0` endpoint function 0 configuration/capability fields. It ends mid-margining sequence at `BIF_CFG_DEV0_EPF0_LANE_4_MARGINING_LANE_STATUS`, before the remaining lane margining fields and file footer.

## APIs And Data Defined

The exported API surface is the macro namespace for register-field extraction and construction. Consumers combine these macros with AMDGPU helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, direct mask operations, or generated register offsets from the matching offset header.

Visible register families include:

- Boundary carry-in from `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_STATUS`: the last `POISONED_TLP_EGRESS_BLOCKED_STATUS_MASK` line belongs to a register whose shifts and earlier masks are outside this chunk.
- `BIF_CFG_DEV1_RC_PCIE_*` advanced error reporting fields: uncorrectable error mask/severity, correctable error status/mask, AER capability/control, header logs, root error command/status, error source ID, and TLP prefix logs.
- `BIF_CFG_DEV1_RC_PCIE_SECONDARY_*`, `LINK_CNTL3`, lane error status, per-lane equalization control for lanes 0-15, ACS enhanced capability/control, data-link feature capability/status, 16 GT/s PHY/link status, per-lane 16 GT/s equalization controls, and per-lane PCIe margining controls/status for lanes 0-15.
- `BIF_CFG_DEV0_EPF0_*` conventional PCI configuration header fields: vendor/device IDs, command/status, revision/class fields, cache/latency/header/BIST, BARs, CardBus CIS pointer, adapter/ROM/capability pointers, interrupt/min-grant/max-latency, and vendor/PM capability blocks.
- `BIF_CFG_DEV0_EPF0_PCIE_*` PCIe capability fields: device/link capability/control/status, second-generation device/link capability/control/status, MSI/MSI-X controls and tables, vendor-specific capability, virtual channel resources, device serial number, AER status/mask/severity/log fields, BAR enhanced capability, power budget, dynamic power allocation, secondary PCIe extended capability, lane error/equalization, ACS, ATS, Page Request, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data-link feature, 16 GT/s PHY/link, and lane margining prefix.

Common field groups are PCIe-standard bit positions: AER bits such as DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, atomic egress blocked, TLP prefix blocked, and poisoned egress blocked; link/device controls such as max payload/read request, error reporting enables, relaxed ordering, no-snoop, LTR, OBFF, completion timeout, and atomic operation controls; virtualization/IOMMU features such as ATS, Page Request, PASID, ARI, SR-IOV, and TPH requester fields.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is textual: comments name a register, followed by all visible `__SHIFT` definitions for that register and then its `_MASK` definitions.

The indirect consuming flow is:

1. NBIO 7.2.0 implementation code includes this header alongside `nbio_7_2_0_offset.h`.
2. Driver code reads or prepares a PCIe/NBIO register value using SOC15, PCIE, or PCIE_PORT register helpers.
3. Field helpers or bitwise operations apply the `__SHIFT` and `_MASK` constants from this header.
4. The resulting value is written back to hardware, or decoded for status/error reporting.

`sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes this header. In the visible driver file, many active uses are for other NBIO fields, but the include exposes the `BIF_CFG_DEV*_...` field macros in this chunk to the NBIO 7.2.0 translation unit and any future code using these PCIe configuration registers.

## State And Data Effects

The chunk itself has no mutable state and performs no hardware reads or writes. Its constants describe the layout of mutable PCIe/NBIO configuration and status registers.

State represented by these fields includes:

- PCIe AER status, masking, severity, header logs, root error command/status, and source IDs.
- Per-lane equalization, 16 GT/s equalization status, parity mismatch status, lane error status, and lane margining controls/status.
- Endpoint command/status capabilities such as memory/IO/bus-master enable, interrupt disable, error status bits, BAR decode layout, ROM BAR, and capability-list linkage.
- MSI and MSI-X message controls, addresses, data, masks, pending bits, table offsets, PBA offsets, and enable/mask-all controls.
- Power management, link power, LTR, DPA, power budget, and data-link feature state.
- ACS, ATS, Page Request Interface, PASID, multicast, ARI, SR-IOV, and TPH requester configuration state.

The shift/mask pairs are not defaults. They are bit-field layout metadata. A field may be read-only status, write-one-to-clear status, read/write control, capability advertisement, address/table encoding, or reserved hardware-defined state depending on the corresponding register semantics.

## Dependencies

- Matching register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`. Examples visible for this chunk include `cfgBIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_MASK` at `0x0158`, `cfgBIF_CFG_DEV1_RC_PCIE_LINK_CNTL3` at `0x0274`, `cfgBIF_CFG_DEV0_EPF0_DEVICE_CNTL2` at `0x008c`, `cfgBIF_CFG_DEV0_EPF0_PCIE_LTR_CAP` at `0x0324`, and `cfgBIF_CFG_DEV0_EPF0_MARGINING_PORT_STATUS` at `0x0446`.
- Direct include consumer for this exact header in this tree: `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c`.
- Field helper dependencies are provided elsewhere in AMDGPU register helper infrastructure, especially `REG_SET_FIELD` and `REG_GET_FIELD`, plus low-level accessors such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE`, `WREG32_PCIE`, `RREG32_PCIE_PORT`, and `WREG32_PCIE_PORT`.
- This header is part of a generated ASIC-register family. Correct use depends on keeping offset, shift/mask, and any default/header variants generated from the same NBIO 7.2.0 source database.
- Similar macro families exist in other NBIO/NBIF versions (`nbio_7_7_0_sh_mask.h`, `nbio_7_9_0_sh_mask.h`, `nbio_7_11_0_sh_mask.h`, `nbif_6_3_1_sh_mask.h`). They are useful for comparison but are not interchangeable ABI contracts.

## Risks And Invariants

- Every numeric value is a hardware ABI contract. A one-bit shift or mask error can silently program or decode the wrong PCIe field while compiling cleanly.
- The macro naming pattern is part of the API. Consumers may rely on exact register and field tokens through helper macros, so renaming `BIF_CFG_DEV0_EPF0_*`, `BIF_CFG_DEV1_RC_*`, `__SHIFT`, or `_MASK` forms is risky.
- This range mixes root-complex `DEV1_RC` and endpoint `DEV0_EPF0` fields. The same-looking PCIe feature names may map to different device/function/register offsets; consumers must pair a field macro with the matching offset namespace.
- Some registers are narrower than 32 bits but represented with `L` masks such as `0x0001L`, `0xFFFFL`, or `0xFF00L`. Callers must preserve surrounding bits when updating subfields in shared config words.
- Full-width masks such as `0xFFFFFFFFL` appear for header logs, TLP prefix logs, BARs, MSI addresses, serial-number dwords, and multicast/block registers. These are intentional payload/address fields, not indicators that all bits are always writable.
- Repeated lane families are index-sensitive. Lanes 0-15 have near-identical equalization and margining fields; copy/paste or generated-order mistakes can target the wrong lane while retaining plausible names and masks.
- Capability-list fields use `CAP_ID`, `CAP_VER`, and `NEXT_PTR` layouts repeatedly. These define linked capability chains; corrupting either the field layout or the matching offset can make PCIe capability discovery inconsistent.
- The chunk boundaries are arbitrary. The first line belongs to a register started in the previous chunk, and the ending register family continues after this chunk. Chunk-local validation should not assume section completeness.

## Unresolved Cross-Chunk References

- `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_STATUS` begins before line 2447. This chunk only includes its final `POISONED_TLP_EGRESS_BLOCKED_STATUS_MASK`; the register comment, shifts, and earlier status masks are in the previous chunk.
- Earlier `DEV1_RC` conventional config and PCIe capability fields are outside this chunk, so the full `DEV1_RC` capability path and preceding address-block context must be merged from adjacent research.
- `BIF_CFG_DEV0_EPF0_LANE_4_MARGINING_LANE_STATUS` is complete within this chunk, but lanes 5-15 margining control/status definitions continue after line 4912, along with later file content and the closing include guard.
- Offset interpretation for all macros requires `nbio_7_2_0_offset.h`; this chunk only defines bit positions and masks, not register addresses.
- Runtime behavior for write-one-to-clear status bits, read-only capability bits, reserved fields, and PCIe side effects is not encoded in this generated header. That requires hardware documentation or consumers in driver code.
