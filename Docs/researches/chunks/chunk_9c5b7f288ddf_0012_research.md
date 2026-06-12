# Chunk Research: chunk_9c5b7f288ddf_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`  
Line range: 27186-29605

## Scope

This chunk is a generated AMD NBIO 4.3.0 register shift/mask header slice. It contains only preprocessor `#define` constants and register/address-block comments; there are no C functions, structs, enums, executable statements, or conditional compilation directives in the requested range.

The slice covers PCIe configuration-space field definitions for SR-IOV-style virtual functions under `BIF_CFG_DEV0_EPF0_VF*_0`. It starts in the middle of VF10 `DEVICE_CAP2`, after that register's `__SHIFT` definitions, then covers the rest of VF10 PCIe capability/error/logging tail. It then covers the full visible VF11 and VF12 config-space blocks, and most of VF13 up through the shift definitions for `PCIE_UNCORR_ERR_MASK`. The chunk ends before VF13 `PCIE_UNCORR_ERR_MASK` mask constants and before the later VF13 AER continuation.

## APIs And Exports

The exported API surface is 2,140 global C preprocessor macros. They follow the generated AMD register-field convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros are not type-safe and have no linkage. Consumers combine them with corresponding config/MMIO offset macros from `nbio_4_3_0_offset.h` and register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32*`, and `WREG32*`.

Within this chunk the macros define bit positions and masks for PCI configuration registers for `BIF_CFG_DEV0_EPF0_VF10_0`, `VF11_0`, `VF12_0`, and `VF13_0`. A search of AMDGPU C sources in this repository found no direct users of the specific `BIF_CFG_DEV0_EPF0_VF1[0-3]_0_*` macro names, but the header is included by NBIO 4.3.0 code and SMU 13 code paths. The definitions therefore appear to be part of the generated ASIC register contract and may be available for diagnostics, firmware-facing code, future enablement, or code that is compiled outside the searched subset.

## Register Coverage

The visible VF10 tail contains:

- The mask half of `BIF_CFG_DEV0_EPF0_VF10_0_DEVICE_CAP2`, including completion timeout support, ARI, AtomicOp, CAS128, LTR, TPH, 10-bit tags, OBFF, extended format/TLP prefix support, emergency power reduction, and FRS support.
- `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`, describing PCIe capability 2 controls and status such as target link speed, compliance entry, de-emphasis, equalization status, crosslink resolution, downstream presence, and DRS message reception.
- MSI/MSI-X capability fields, message address/data/mask/pending registers, table and PBA descriptors.
- Vendor-specific enhanced capability header and scratch registers.
- Advanced Error Reporting capability list, uncorrectable/correctable error status, mask, severity, AER capability/control, header logs, TLP prefix logs, ARI enhanced capability/control, routing ID interpretation capability, and RTR data registers.

The VF11 and VF12 sections each start at their address-block comments and include a full PCI configuration function layout:

- Standard PCI header fields: vendor/device ID, command, status, revision/class code, cache line, latency, header type, BIST, BARs 1-6, CardBus CIS pointer, subsystem/adapter ID, ROM base address, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability fields: capability list pointer, capability flags, device capability/control/status, link capability/control/status, and the PCIe capability 2 registers.
- MSI/MSI-X fields: capability list IDs and next pointers, MSI enable/multiple-message/64-bit/per-vector/extended-data controls, low/high message addresses, data, masks, pending bits, MSIX table size, function mask, enable bit, table BAR indicator, table offset, PBA BAR indicator, and PBA offset.
- Vendor-specific enhanced capability, AER enhanced capability, AER uncorrectable/correctable error controls and logs, ARI capability/control, and RTR data fields.

The VF13 section repeats the same standard PCI header, PCIe capability, MSI/MSI-X, vendor-specific, and AER setup through `PCIE_UNCORR_ERR_STATUS`. It then begins `PCIE_UNCORR_ERR_MASK` with shift constants for DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, AtomicOp egress blocked, and TLP prefix blocked fields.

## Control Flow

There is no local control flow in this chunk. Runtime behavior is implied by downstream code that uses the constants to pack or extract PCIe configuration fields:

1. Driver or firmware-facing code selects the matching NBIO 4.3.0 config-space register offset from the offset header.
2. The code uses the field `__SHIFT` and `_MASK` macro pair to encode a write value, decode a read value, or build a bitmask for read-modify-write.
3. Hardware state changes are observed through PCIe/NBIO configuration registers, interrupt status, AER status, or MSI/MSI-X state. Any polling, acknowledgement, or write-one-to-clear behavior is implemented by the caller and is not described in this header slice.

The main implied flows are PCI command/status programming, BAR and ROM-base sizing or aperture setup, PCIe link capability/control/status inspection, MSI/MSI-X setup, AER error masking and severity selection, AER log capture, ARI capability management, and RTR/routing-related capability reads.

## State

This chunk stores no software state. It describes hardware-backed configuration and status state for NBIO virtual-function PCIe config blocks.

Important hardware state represented here includes:

- Device identity and PCI header state: vendor ID, device ID, revision/class codes, command enables, status flags, BAR register contents, ROM base, subsystem/adapter ID, capability pointer, and interrupt routing fields.
- PCIe capability state: max payload/read request sizes, relaxed ordering, no-snoop, AUX power PM, phantom functions, extended tags, role-based error reporting, link speed/width/aspm/L0s/L1/link-disable/retrain/common-clock/extended-sync controls, slot clock, data link active, bandwidth management/autonomous bandwidth status, and PCIe capability 2 fields such as AtomicOp, ARI, LTR, OBFF, 10-bit tags, TLP prefixes, and FRS.
- Interrupt state: MSI/MSI-X enable bits, multiple-message controls, 64-bit address support, per-vector masking, message addresses/data, masks, pending bits, MSIX table metadata, and MSIX PBA metadata.
- AER state: uncorrectable status/mask/severity bits, correctable status/mask bits, first error pointer, ECRC generation/check controls, multi-header recording controls, completion timeout log capability, header log dwords, and TLP prefix log dwords.
- Capability-chain state: capability IDs, versions, and next pointers for PCIe, MSI/MSI-X, vendor-specific enhanced capabilities, AER, ARI, and RTR blocks.

## Dependencies

Direct dependencies are the paired NBIO 4.3.0 offset header and the AMDGPU register access/bitfield helper macros that consume these shift/mask constants. This file names field positions but does not define register offsets, access widths, reset values, legal enumerations, side effects, or sequencing constraints.

The definitions are tied to the NBIO 4.3.0 hardware register layout. The same logical PCIe config fields appear repeatedly for each virtual function and in other NBIO-generation headers, so consumers must include the ASIC-matched header and avoid mixing fields from a different NBIO version.

The chunk also depends on adjacent portions of the same generated file for complete logical register blocks: VF10 `DEVICE_CAP2` starts before this line range, and VF13 `PCIE_UNCORR_ERR_MASK` continues after this line range.

## Risks

- **Generated-header integrity:** A wrong mask or shift can silently target the wrong PCIe config bit, potentially breaking VF enumeration, interrupt delivery, AER policy, link control, or capability reporting.
- **Partial boundary risk:** The chunk begins with only the VF10 `DEVICE_CAP2` masks; its shift constants are in the previous chunk. It ends with only VF13 `PCIE_UNCORR_ERR_MASK` shift constants; the masks are in the next chunk.
- **Repeated VF layout drift:** VF11, VF12, and VF13 repeat nearly identical config layouts. Manual edits or partial regeneration could leave one VF inconsistent while names still compile.
- **Access semantic opacity:** The macros do not identify read-only, read/write, sticky, write-one-to-clear, reserved, or hardware-owned fields. A caller needs the PCIe spec, AMD register spec, or established driver flow before writing status/error registers.
- **High-bit and full-width literals:** Many masks use `0x80000000L` or `0xFFFFFFFFL`. Consumers should keep values in unsigned 32-bit register types to avoid sign-extension or truncation surprises.
- **Cross-generation collision:** These are unscoped macros. Similar register/field names exist in other NBIO headers, so include ordering and ASIC selection matter.
- **No direct in-tree users found for VF10-VF13 names:** The specific macros may be generated for completeness. Lack of visible users makes stale or incorrect fields less likely to be caught by ordinary build or runtime paths.

## Unresolved Cross-Chunk References

- The previous chunk is required for the `BIF_CFG_DEV0_EPF0_VF10_0_DEVICE_CAP2` comment and all of that register's `__SHIFT` definitions through `FRS_SUPPORTED__SHIFT`.
- The next chunk is required for `BIF_CFG_DEV0_EPF0_VF13_0_PCIE_UNCORR_ERR_MASK` mask constants, including the poison/TLP-prefix-related masks, and for subsequent VF13 AER severity/correctable/log/ARI/RTR fields.
- `nbio_4_3_0_offset.h` is required to map the field names in this chunk to actual config-space offsets such as the standard PCI header registers, PCIe capability offsets, MSI/MSI-X offsets, vendor-specific capability offsets, and AER offsets.
- Legal field values, reset defaults, privilege/SR-IOV ownership, host-versus-guest accessibility, write-one-to-clear behavior, and hardware sequencing rules are not visible in this shift/mask-only slice.
- Runtime behavior for NBIO 4.3.0 PCIe programming is implemented in other AMDGPU, SMU, PCI, firmware, or hypervisor-facing code; this chunk only exposes the generated bit layout.
