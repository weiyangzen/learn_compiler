# Chunk Research: chunk_74175e0542e8_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 66352-68770

## Scope

This chunk is a generated NBIO 2.3 register shift/mask header slice for BIF PCI configuration-space fields on SR-IOV-style virtual functions. It contains only C preprocessor constants and register-block comments. There are no functions, structs, enums, includes, conditionals, inline helpers, or executable statements in this range.

The requested range starts in the middle of `BIF_CFG_DEV0_EPF0_VF12_0_DEVICE_CAP`, continues through the rest of VF12's visible PCIe capability, MSI/MSI-X, vendor-specific, AER, ATS, and ARI field macros, covers complete generated blocks for VF13 and VF14, and then covers VF15 from base PCI config fields through the `PCIE_ADV_ERR_RPT_ENH_CAP_LIST` block. It ends on the comment for `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_UNCORR_ERR_STATUS`, with that register's field definitions starting in the following chunk.

The visible range has 2,142 `#define` lines: 1,070 `__SHIFT` constants and 1,072 `_MASK` constants. The mismatch is expected because the chunk begins after two VF12 `DEVICE_CAP` shift definitions but still includes their masks.

## APIs And Data Defined

The public API surface is a large macro namespace of the form:

- `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>_MASK`

These macros describe bit positions and bit masks within PCI configuration registers for device 0, endpoint function 0, virtual functions 12 through 15. They are intended to be paired with address/offset macros from the matching NBIO offset header and consumed by AMDGPU register-access helpers or generated register tables.

Visible VF12 coverage includes:

- Tail of `DEVICE_CAP`, then `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI and MSI-X capability fields: capability list IDs and next pointers, MSI enable/multiple-message/64-bit/per-vector-mask controls, message address/data/mask/pending registers, MSI-X table size/function-mask/enable, table BAR indicator/offset, and PBA BAR indicator/offset.
- Vendor-specific extended capability fields: capability ID, version, next pointer, VSEC ID/revision/length, and two 32-bit scratch fields.
- Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, TLP prefix logs.
- ATS and ARI extended capability fields and controls, including invalidate queue depth, page-aligned request support, stall control, next function number, and function group fields.

VF13 and VF14 each expose a full repeated PCI config field set in this chunk:

- Standard config header fields: vendor/device ID, command/status, revision/prog interface/subclass/base class, cache line, latency, header type, BIST, BARs 1-6, CardBus CIS pointer, adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability, device, link, MSI/MSI-X, vendor-specific, AER, ATS, and ARI blocks matching the VF12 pattern.

Visible VF15 coverage includes:

- Standard config header fields through `MAX_LATENCY`.
- PCIe capability and device/link capability/control/status blocks.
- MSI/MSI-X capability fields.
- Vendor-specific capability and AER enhanced capability list fields.
- The chunk ends immediately before the VF15 `PCIE_UNCORR_ERR_STATUS` shift/mask definitions.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants only. Runtime behavior appears when external code includes this header and applies the macros to register values.

The implied consuming flow is:

1. A driver source includes the NBIO 2.3 offset header together with this shift/mask header.
2. The caller chooses a BIF config register for a specific VF, commonly through generated register names or token-pasting helper macros.
3. For writes, the caller shifts a field value by `__SHIFT`, masks it with `_MASK`, combines it into a register word, and writes through an MMIO or indirect config-space accessor.
4. For reads, the caller masks the register value with `_MASK` and shifts down by `__SHIFT` to decode the field.

The macro groups imply hardware control and status flows, but this chunk does not implement them. Examples include enabling PCI command bits, initiating FLR via `INITIATE_FLR`, controlling link retraining or disable bits, enabling MSI/MSI-X, managing AER status/mask/severity registers, and enabling ATS/ARI features.

## State And Data Effects

This header has no mutable software state and performs no I/O by itself. The represented state is hardware PCI configuration-space state for NBIO/BIF virtual functions.

State categories visible in this chunk include:

- PCI command/status state: I/O, memory, bus master, special cycle, memory-write-and-invalidate, VGA palette snoop, parity/error response, SERR, fast back-to-back, interrupt disable, and status/error bits.
- BAR and ROM configuration state: 32-bit BAR masks, ROM base address, ROM enable, and adapter ID.
- PCIe device/link state: payload size, read request size, relaxed ordering, no-snoop, extended tags, FLR capability/control, link speed/width, ASPM/PM support, retrain/link-disable/common-clock controls, negotiated link status, and Gen2+ link-control/status fields.
- Power/error reporting state: PME/status-related fields in the standard status blocks, emergency power reduction indicators, correctable and uncorrectable AER bits, AER masks, severity selection, header logs, and TLP prefix logs.
- Interrupt state: MSI and MSI-X enable, vector count/capability fields, 64-bit MSI address/data/mask/pending fields, MSI-X table/PBA offsets, and function mask.
- Extended capability chain state: PCIe vendor-specific, AER, ATS, and ARI capability headers all include `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields that form the extended config capability list.
- Address translation and routing state: ATS invalidate queue depth, page-aligned request support, global invalidate, STU, enable, ARI next-function pointer, function-group, and multifunction-group controls.

Many fields are single-bit controls or status bits, but several are packed multi-bit values, such as `MAX_PAYLOAD_SIZE`, `MAX_READ_REQUEST_SIZE`, `LINK_WIDTH`, `PORT_NUMBER`, `SUPPORTED_LINK_SPEED`, MSI message count, MSI-X table size, VSEC length, AER ECRC controls, ATS queue depth/STU, ARI next function number, and function group. Consumers must treat the mask width as authoritative.

## Dependencies

- The matching NBIO 2.3 offset/address header is required to locate the registers described by these masks and shifts. This chunk only describes bit layout.
- External AMDGPU/NBIO/BIF code is responsible for reading and writing the registers. No register access helpers are defined here.
- The constants are generated from an ASIC register database or hardware description outside this source slice. Manual edits would be risky because repeated VF blocks are expected to stay structurally identical where hardware layout is identical.
- This range depends on adjacent chunks for complete VF12 and VF15 blocks. VF12 starts before this chunk, and VF15 continues after it.
- The macro naming convention is a dependency for token-pasting consumers. Register and field spelling, VF number, and suffix shape must remain stable.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can make a driver program the wrong PCIe config bit for a virtual function.
- Repetition across VF12, VF13, VF14, and VF15 makes copy/generation mistakes plausible. Same-named registers for different VF numbers must not be mixed with the wrong offsets.
- The first visible register is partial: `BIF_CFG_DEV0_EPF0_VF12_0_DEVICE_CAP` is missing the visible `MAX_PAYLOAD_SUPPORT` and `PHANTOM_FUNC` shift definitions in this chunk, while their masks are present. Pair-count checks must account for this boundary.
- The last visible line is only the comment for `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_UNCORR_ERR_STATUS`; its shifts and masks are outside this chunk. Parsers must not treat that comment as a complete register block.
- Reserved fields, scratch fields, capability-list pointers, and BAR-like fields are exposed as masks even when normal driver code should preserve or treat them cautiously.
- AER status, mask, and severity registers use similar field names with different semantics. Code generation or manual review must distinguish status bits from mask bits and severity bits.
- MSI/MSI-X fields include enable and mask/function-mask controls. Incorrect use can suppress interrupts or expose vectors incorrectly for a VF.
- Link control fields such as `LINK_DIS`, `RETRAIN_LINK`, autonomous bandwidth interrupt enables, target link speed, compliance controls, and hardware autonomous speed/width disables are hardware-sensitive and require sequencing outside this header.
- Several masks use 32-bit `L` suffixed literals such as `0xFFFFFFFFL`, `0xFFF00000L`, and `0x80000000L`. Consumers should use unsigned-safe register helper paths to avoid signed long promotion surprises on unusual build targets.

## Unresolved Cross-Chunk References

- Lines before 66352 contain the start of `BIF_CFG_DEV0_EPF0_VF12_0_DEVICE_CAP`, including at least `MAX_PAYLOAD_SUPPORT__SHIFT` and `PHANTOM_FUNC__SHIFT`, plus earlier VF12 standard config and PCIe capability blocks.
- Lines 68771 and later contain the full `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_UNCORR_ERR_STATUS` definitions, followed by the rest of VF15 AER, ATS, ARI, and later generated VF blocks.
- Absolute register offsets and any indirect addressing model are not visible in this chunk; they must be resolved from the corresponding NBIO offset header and the surrounding generated register metadata.
- Runtime consumers and hardware sequencing rules are outside this chunk. The real programming flows for FLR, link retraining, MSI/MSI-X setup, ATS/ARI enablement, AER handling, and VF config-space access must be inferred from AMDGPU/NBIO driver code and hardware documentation.
- The surrounding oversized-file chunk set is needed to determine whether all VF blocks from this generated header are complete and structurally consistent across the full file.
