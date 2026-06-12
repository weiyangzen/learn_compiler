# Chunk Research: chunk_68476c1634c2_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 31816-34252

## Scope

This chunk is a generated bitfield shift/mask slice for NBIO 7.4 PCIe configuration-space registers under `BIF_CFG_DEV0_EPF0`. It starts inside the `BIF_CFG_DEV0_EPF0_VF0_0_PCIE_CORR_ERR_STATUS` definitions, contains the end of the VF0 advanced error reporting and ATS/ARI capability fields, then covers complete generated field definitions for VF1, VF2, and VF3, and ends in the middle of VF4 `DEVICE_CAP2`.

The range is data-only C preprocessor content. It contains no functions, structs, enums, executable statements, or include-guard changes. Its visible API consists of `#define` constants for field shifts and masks. There are 2,140 visible `#define` lines in the requested range: 94 for the tail of VF0, 602 each for VF1/VF2/VF3, and 240 for the beginning of VF4.

Visible address-block markers introduce:

- `nbio_nbif0_bif_cfg_dev0_epf0_vf1_bifcfgdecp` at line 31928.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf2_bifcfgdecp` at line 32612.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf3_bifcfgdecp` at line 33296.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf4_bifcfgdecp` at line 33980.

## APIs And Data Defined

- Each macro follows the generated convention `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>__SHIFT` or `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants give the bit offset of a field within a PCI config register. `*_MASK` constants give the bit mask for extracting or updating that field.
- VF1, VF2, and VF3 each expose the same 602-definition PCI config-space field surface. VF4 begins the same pattern but only reaches `DEVICE_CAP2` shift definitions before the chunk boundary.
- Basic PCI header fields include vendor/device IDs, command/status, revision and class code bytes, cache-line and latency registers, header/BIST fields, six BAR-style `BASE_ADDR_*` registers, subsystem adapter ID, ROM base, capability pointer, and interrupt line/pin.
- PCIe capability fields cover capability-list headers, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and slot-capability/status placeholders.
- Interrupt capability fields cover MSI and MSI-X headers/control registers, MSI message address/data/mask/pending fields, MSI-X table and PBA BAR/offset fields, plus enable/mask/table-size state.
- Vendor-specific and AER extended capability fields cover enhanced capability headers, vendor-specific payload registers, uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, TLP header logs, TLP prefix logs, ATS, and ARI.
- AER uncorrectable fields include data link protocol, surprise down, poisoned TLP, flow-control protocol, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, atomic-op egress blocked, and TLP prefix blocked fields.
- AER correctable fields include receiver error, bad TLP, bad DLLP, replay rollover, replay timeout, advisory non-fatal, correctable internal error, and header-log overflow fields.
- ATS fields include enhanced capability list fields, invalidate queue depth, page-aligned request, global invalidate support, STU, and ATC enable. ARI fields include enhanced capability list fields, MFVC/ACS function-group capability or enable bits, next function number, and function group.

## Control Flow

There is no runtime control flow in this chunk. The constants are consumed by AMDGPU/NBIO register access code and generated register-table macros at compile time.

The typical consumer flow is:

1. A source file includes the NBIO 7.4 register offset header and this matching shift/mask header.
2. Token-pasting macros select a symbolic register field such as `BIF_CFG_DEV0_EPF0_VF2_0_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK`.
3. Driver code reads a hardware register or PCI configuration register, applies the mask and shift to extract or update a field, and writes the value back when the register is writable.
4. For status/error registers, consumers may inspect or clear bits according to PCIe and ASIC-specific semantics outside this header.

This chunk therefore affects control flow indirectly: incorrect masks or shifts can make later code branch on the wrong PCIe capability, error, link, MSI, ATS, or ARI state.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware-visible state for virtual functions VF0 through VF4 of device 0, endpoint function 0.
- Consumer-visible state includes PCI command enables, PCI status/error flags, BAR values, subsystem IDs, capability-chain pointers, interrupt capability state, PCIe device/link capability and control state, AER status and masks, header/prefix logs, ATS configuration, and ARI configuration.
- The VF1/VF2/VF3 groups are structurally parallel. Consumers can use the same field names with only the VF number changed, but each macro name targets a distinct VF namespace.
- VF0 and VF4 are partial in this chunk. VF0 state visible here is only the tail of AER corrected error status/mask/control/logging plus ATS/ARI. VF4 state visible here is the start of conventional PCI and PCIe capability fields through the `DEVICE_CAP2` shift side.

## Dependencies

- The matching offset definitions for these registers are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h`; this chunk only supplies field layout, not register addresses.
- Consumers normally depend on AMDGPU register helpers and macro layers that combine offsets, masks, and shifts, such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32`, `WREG32`, and PCI/NBIO access wrappers in the surrounding driver.
- The bit meanings align with PCI/PCIe configuration-space concepts, including PCI command/status, PCIe capability, MSI/MSI-X, AER, ATS, and ARI. This header encodes the ASIC-specific macro names and masks rather than implementing the protocol.
- Adjacent generated chunks define the parts of VF0 before line 31816 and VF4 after line 34252. Complete per-VF reasoning requires those neighboring ranges.
- Because this is a generated ASIC register header, the ultimate dependency is the AMD register database or generation pipeline that produced the macro names and bit layouts.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A wrong mask or shift can silently make the driver read, test, clear, or set the wrong hardware bit.
- Macro names are part of the API. Token-pasting users require the VF number, register name, field name, and suffix spelling to remain exact.
- VF1, VF2, and VF3 are expected to stay layout-identical in this chunk. Accidental divergence among these repeated blocks would compile but could make one VF behave differently from its siblings.
- Some fields are multi-bit ranges, such as `DEVSEL_TIMING`, payload sizes, read request sizes, link width/speed, port number, table size, BIR/table offsets, capability IDs, and next pointers. Consumers must apply both mask and shift, not treat every mask as a boolean.
- Error status, error mask, and error severity registers have deliberately similar field names but different semantics. A caller must not substitute `*_STATUS_MASK`, `*_MASK_MASK`, and `*_SEVERITY_MASK` macros interchangeably just because their bit positions often match.
- The chunk boundary splits logical registers. Line 31816 begins after earlier VF0 `PCIE_CORR_ERR_STATUS` shift definitions, and line 34252 stops after the last visible VF4 `DEVICE_CAP2` shift definition while the corresponding `DEVICE_CAP2` mask definitions are in the next chunk.
- Manual edits are high risk because this is repetitive generated content. Formatting-only or regeneration changes should preserve the comment/register grouping because it is the easiest local way to audit repeated VF blocks.

## Unresolved Cross-Chunk References

- The beginning of `BIF_CFG_DEV0_EPF0_VF0_0_PCIE_CORR_ERR_STATUS` is before this range. The current chunk starts at `CORR_INT_ERR_STATUS__SHIFT` and `HDR_LOG_OVFL_STATUS__SHIFT`, so the earlier shifts for receiver, bad TLP/DLLP, replay, timeout, and advisory non-fatal status are cross-chunk.
- VF0 conventional PCI, MSI/MSI-X, vendor-specific, and uncorrectable AER fields are outside this range, as are the preceding parts of VF0 AER severity.
- VF4 `DEVICE_CAP2` masks and all later VF4 registers after `DEVICE_CAP2` are outside this chunk, including `DEVICE_CNTL2`, link/slot/MSI/MSI-X/vendor-specific/AER/ATS/ARI fields.
- Any VF5 or later generated address blocks, if present in the file, are beyond this requested line range.
- The offset header, base-address mapping, actual NBIO register access call sites, and tests or hardware validation coverage are not visible in this chunk.
