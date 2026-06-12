# Chunk Research: chunk_a77d4c7871b9_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 34357-36791

## Scope

This chunk is a generated AMD NBIO 6.1 shift/mask header segment for BIF configuration-space register fields. It contains only C preprocessor constants using the generated `#define <REGISTER>__<FIELD>__SHIFT` and `#define <REGISTER>__<FIELD>_MASK` naming convention. It defines no functions, types, storage, includes, or executable code.

The range starts inside `BIF_CFG_DEV0_EPF0_VF11_1_PCIE_UNCORR_ERR_STATUS`, continues through the tail of VF11 PCIe AER, ATS, and ARI field definitions, then covers the repeated configuration field blocks for virtual functions VF12, VF13, and VF14. It ends inside the VF15 `DEVICE_CAP2` mask definitions, after the first four masks for that register.

## APIs And Macro Surface

The public API surface is the set of generated field macros consumed by AMDGPU/NBIO code when composing or decoding PCI configuration-space values for SR-IOV virtual functions:

- VF11 tail: advanced error reporting fields for uncorrectable status, uncorrectable mask, uncorrectable severity, correctable status/mask, AER capability/control, header logs, TLP prefix logs, ATS capability/control, and ARI capability/control.
- VF12, VF13, and VF14: complete repeated blocks for PCI config identity and header fields, BARs, subsystem adapter ID, ROM base, capability pointers, interrupt line/pin, PCIe capability, device/link capability, control, and status registers, second-generation device/link/slot registers, MSI and MSI-X capability registers, vendor-specific enhanced capability registers, AER registers, ATS registers, and ARI registers.
- VF15 partial: identity/header fields through PCIe device/link capability, control, and status, ending partway through `DEVICE_CAP2`.

The macro values are bit positions and masks only. Register addresses, offsets, reset values, access permissions, and read/write behavior are provided elsewhere, most likely in sibling generated NBIO offset headers and hardware documentation.

## Control Flow

There is no C control flow in this chunk. Consumers create control flow externally by reading or writing hardware config registers and using these constants to isolate fields.

The implied hardware flows visible from field naming are:

- PCIe command/status programming, including I/O, memory, bus mastering, parity, SERR, interrupt disable, capability-list status, and error status bits.
- PCIe link and device setup, including payload/read request sizes, relaxed ordering, extended tags, no-snoop, FLR initiation, link retrain/disable, common-clock configuration, ASPM-related controls, link speed, link width, and link-bandwidth notifications.
- MSI/MSI-X setup through message control, address/data, masks, pending bits, table and PBA BAR/offset fields.
- AER observation and policy through uncorrectable/correctable status, mask, severity, header log, TLP prefix log, and ECRC/multi-header capability/control fields.
- ATS and ARI capability/control handling through invalidate queue depth, ATC enable, STU, ARI forwarding, function group, and next-function fields.

## State Represented

The state modeled here is static bitfield layout for NBIO/BIF PCIe virtual-function config space:

- Identity and class state: vendor/device IDs, revision ID, programming interface, subclass, base class, header type, BIST, subsystem vendor ID, and subsystem ID.
- Resource mapping state: six BAR/base-address registers, ROM base address, MSI-X table and PBA offsets/BIR fields.
- PCIe capability state: device capabilities, link capabilities, device/link control, device/link status, second-generation device/link/slot fields, atomic operation support, LTR, OBFF, end-to-end TLP prefix support, completion-timeout controls, and ARI support.
- Interrupt state: legacy interrupt line/pin, MSI enable and multi-message fields, 64-bit/per-vector mask capability, MSI mask/pending words, MSI-X enable/mask/table-size fields.
- Error-reporting state: AER uncorrectable/correctable error status and masks, severity selection, first-error pointer, ECRC generation/check controls, multi-header receipt controls, and header/TLP-prefix logs.
- Translation/routing state: ATS capability/control fields and ARI enhanced capability/control fields.

VF12, VF13, and VF14 are mechanically parallel, which strongly suggests a generated per-VF template. VF15 follows the same pattern but is incomplete within this line range.

## Dependencies

This chunk depends on the broader AMD generated register-header contract:

- C consumers need matching NBIO 6.1 register address/offset definitions to know which config-space register each shift/mask pair applies to.
- Bitfield helpers elsewhere in the driver must combine these constants with register values through masking and shifting; this file does not provide helper macros or accessors by itself.
- Correct semantics depend on PCIe, AER, MSI/MSI-X, ATS, ARI, and AMD NBIO hardware documentation. Names expose likely semantics, but the header does not encode read-only, write-one-to-clear, self-clearing, or reserved-bit behavior.
- Adjacent chunks are required for register definitions split by the requested range boundaries.

## Risks

- Manual edits are high risk because each constant encodes hardware-visible bit positions. A single wrong mask or shift can silently corrupt PCIe config-space programming for a virtual function.
- The range begins mid-register: the earlier `BIF_CFG_DEV0_EPF0_VF11_1_PCIE_UNCORR_ERR_STATUS` comment and lower-field shifts are outside this chunk. A merged report must reconstruct the full VF11 register from the previous chunk.
- The range ends mid-register: `BIF_CFG_DEV0_EPF0_VF15_1_DEVICE_CAP2` has only shifts and the first masks through `ATOMICOP_ROUTING_SUPPORTED_MASK`; the remaining masks continue in the next chunk.
- Repeated VF12/VF13/VF14 blocks are likely generated from one template. A duplicated but subtly wrong field in one VF block would compile cleanly and could affect only that virtual function at runtime.
- The header exposes status, mask, clear-like, enable, and control fields uniformly as constants. Consumer code must know which fields are safe to write and must preserve reserved bits during read-modify-write sequences.
- Multi-bit capability fields such as payload size, link width, port number, completion-timeout range/value, OBFF, table size, BAR indicator, and offsets need external encoding rules; masks alone do not define valid values.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete the start of `BIF_CFG_DEV0_EPF0_VF11_1_PCIE_UNCORR_ERR_STATUS` and the earlier VF11 PCIe/vendor-specific capability blocks.
- Previous chunk: needed to determine whether VF11 has the same full identity, BAR, MSI/MSI-X, vendor-specific, AER, ATS, and ARI sequence as VF12 through VF14.
- Next chunk: needed to complete `BIF_CFG_DEV0_EPF0_VF15_1_DEVICE_CAP2` and the rest of the VF15 capability/control/status, MSI/MSI-X, vendor-specific, AER, ATS, and ARI definitions.
- External generated headers: needed to pair these shift/mask macros with register offsets and base-index constants.
- External driver users: needed to confirm which fields are actively used by AMDGPU SR-IOV/NBIO code and which exist only as generated hardware-description coverage.
