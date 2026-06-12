# Chunk Research: chunk_84938ece24df_0041

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 97717-100120

## Scope

This chunk is part of the generated AMD NBIO 7.0 `*_sh_mask.h` register-field header. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks. There are no functions, structs, enums, runtime branches, storage definitions, or direct register accesses in this range.

The visible range starts inside `BIFPLR4_2_PCIE_ESM_CAP_7`, containing only tail masks for ESM speed fields `ESM_25P2G` through `ESM_28P0G`. It then covers the full `// addressBlock: nbio_pcie0_bifplr5_cfgdecp` macro section, from `BIFPLR5_2_VENDOR_ID` through `BIFPLR5_2_PCIE_ESM_CAP_7`. It enters the next `// addressBlock: nbio_pcie0_bifplr6_cfgdecp` section and continues from `BIFPLR6_2_VENDOR_ID` through the shift definitions for `BIFPLR6_2_LINK_STATUS2`.

Approximate visible macro counts in this line range:

- 1,079 `__SHIFT` macros.
- 1,102 `_MASK` macros.
- The mask/shift imbalance is caused by the chunk beginning with `BIFPLR4_2_PCIE_ESM_CAP_7` masks whose shifts are before line 97717, and ending with `BIFPLR6_2_LINK_STATUS2` shifts whose masks are after line 100120.

## APIs And Definitions

The API surface is the macro namespace consumed by AMDGPU NBIO/PCIe code and register helper macros. Each complete field normally has two compile-time constants:

- `REGISTER__FIELD__SHIFT`, giving the bit offset.
- `REGISTER__FIELD_MASK`, giving the already-positioned bit mask.

The `BIFPLR5_2` block exposes a complete PCI/PCIe root-port-like configuration decode surface:

- Standard PCI configuration fields: vendor/device IDs, command/status, revision/class/prog-if, cache line, latency, header/BIST, bus numbering, I/O windows, memory and prefetchable memory windows, capability pointer, interrupt line/pin, bridge control, and extended bridge control.
- Power management capability fields: PM capability list, PM capability attributes, and PM status/control fields such as PME, data select/scale, power state, and bridge-extension status.
- PCI Express capability fields: PCIe capability header, device/link/slot/root capabilities, controls, and status registers, plus second-generation capability/control/status registers such as `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and reserved slot 2 fields.
- MSI and identity/mapping capabilities: MSI capability list/control/address/data fields, subsystem ID capability, MSI mapping capability, and MSI mapping address fields.
- Enhanced PCIe capabilities: vendor-specific capability/header/data fields, virtual channel capability and VC0/VC1 resource control/status fields, device serial number dwords, and Advanced Error Reporting fields.
- AER details: uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, header logs, root error command/status, error source ID, and TLP prefix logs.
- Secondary PCIe and link training details: secondary enhanced capability list, `PCIE_LINK_CNTL3`, lane error status, and per-lane equalization controls for lanes 0 through 15.
- Access Control Services, multicast, L1 PM substates, Downstream Port Containment, RP PIO status/mask/severity/syserror/exception fields, RP PIO logs, and ESM capability/control/status fields.
- ESM capability registers `BIFPLR5_2_PCIE_ESM_CAP_1` through `_7`, exposing many single-bit speed support masks from `ESM_0P0G` style names through `ESM_28P0G`.

The `BIFPLR6_2` block repeats the same generated register schema, but this chunk only includes its beginning: standard PCI configuration fields through bridge/PM/PCIe capability fields, ending in the shift list for `BIFPLR6_2_LINK_STATUS2`. The corresponding `BIFPLR6_2_LINK_STATUS2` masks and later `BIFPLR6_2` capabilities are outside this chunk.

## Control Flow

There is no executable control flow. The only ordering is generated textual ordering by address block and register:

- Tail of previous `BIFPLR4_2` ESM capability masks.
- Complete `nbio_pcie0_bifplr5_cfgdecp` address block.
- Beginning of `nbio_pcie0_bifplr6_cfgdecp` address block.

Runtime control flow lives in driver code that pairs these field constants with matching register address macros. That code is responsible for PCIe enumeration, bridge/window programming, link training, error handling, power management, interrupt/MSI setup, and capability traversal. This chunk only provides the bit positions and masks used by such code.

## State And Data Model

This chunk defines immutable compile-time constants. It does not allocate, initialize, or mutate C state.

The logical data model is a generated hardware register map:

- `BIFPLR4_2_PCIE_ESM_CAP_7` maps one-bit ESM speed-capability fields in a 32-bit capability word.
- `BIFPLR5_2_*` maps one PCIe configuration decode block with standard PCI config-space registers, PCIe capabilities, enhanced capabilities, error-reporting state, link/lane training state, containment/PIO state, and ESM speed capability state.
- `BIFPLR6_2_*` begins a sibling PCIe configuration decode block with the same field naming pattern as `BIFPLR5_2`.

The visible state classes include:

- PCI command/status state: access enables, bus mastering, parity/SERR handling, interrupt disable/status, abort/error status, and DEVSEL timing.
- Bridge aperture state: bus numbers, I/O base/limit, memory base/limit, prefetchable memory base/limit, and upper 32-bit aperture fields.
- PCIe device/link/slot/root state: payload/read-request sizes, error reporting enables, relax/no-snoop settings, link speed/width/training/clock/ASPM controls, slot hotplug/control/status bits, PME root status, and completion timeout/LTR/OBFF/atomic operation fields.
- Interrupt and identity state: MSI enable/multiple-message fields, 32/64-bit MSI address/data fields, subsystem vendor/device IDs, MSI mapping base address fields.
- Reliability and containment state: AER uncorrectable/correctable error bits, root error summary/source fields, DPC control/status/error source, and RP PIO decode status/mask/severity/syserror/exception/log fields.
- Link training detail state: lane error status and repeated lane equalization control fields for lanes 0-15 in `BIFPLR5_2`.
- ESM capability state: dense one-bit speed support maps split across `PCIE_ESM_CAP_1` through `_7`.

Access type, reset value, write-one-to-clear behavior, and hardware side effects are not encoded by these macros. Those semantics must be supplied by the register specification and consumers.

## Dependencies

This fragment has no local include or symbol dependencies beyond the C preprocessor and the surrounding header context. It is useful only with the rest of the generated AMD register-header set and AMDGPU register access infrastructure.

Practical dependencies include:

- Matching NBIO 7.0 register address/offset definitions for the same `BIFPLR4_2`, `BIFPLR5_2`, and `BIFPLR6_2` register names.
- AMDGPU/NBIO helper macros that combine register offsets with `*_SHIFT` and `*_MASK` constants for field extraction, insertion, and read-modify-write operations.
- PCI/PCIe core concepts and hardware register specifications for semantic details such as capability list layout, AER/DPC clear behavior, link training sequencing, MSI programming, and bridge aperture rules.
- Adjacent generated chunks for complete definitions of partial registers at this chunk's boundaries.

## Risks

- Boundary incompleteness: lines 97717-97745 contain only masks for `BIFPLR4_2_PCIE_ESM_CAP_7`; its comment, shifts, and first two masks are before this chunk.
- Boundary continuation: the chunk ends at `BIFPLR6_2_LINK_STATUS2__LINK_EQUALIZATION_REQUEST__SHIFT`; all corresponding `BIFPLR6_2_LINK_STATUS2` masks are after line 100120.
- Generated-name fragility: consumers rely on exact macro names. A typo in a long `BIFPLR*_2_PCIE_*` field name can compile-fail or, worse, select a different valid field if generated or concatenated incorrectly.
- Bitfield correctness risk: wrong shifts or masks would silently target the wrong hardware bits during PCIe setup, link training, error clearing, or capability programming.
- Access-semantics ambiguity: many names indicate status, interrupt, error, or clear-like behavior, but this header does not describe whether fields are read-only, write-one-to-clear, latched, posted, or side-effectful.
- Signedness/width sensitivity: many masks use `L` suffixes, including high-bit values such as `0x80000000L` and `0xFFF80000L`. Consumers should use established AMD bitfield helpers rather than ad hoc signed arithmetic.
- Repetition risk: `BIFPLR5_2` and `BIFPLR6_2` are near-duplicate generated blocks. Copy/paste or table-index mistakes in runtime users could apply a mask from the wrong BIFPLR instance.

## Unresolved Cross-Chunk References

- `BIFPLR4_2_PCIE_ESM_CAP_7` shifts and the masks for `ESM_25P0G` and `ESM_25P1G` are before line 97717.
- The rest of the `BIFPLR6_2_LINK_STATUS2` definition, starting with `CUR_DEEMPHASIS_LEVEL_MASK`, is after line 100120.
- The remainder of the `BIFPLR6_2` address block after `LINK_STATUS2` is outside this chunk and should mirror later PCIe/MSI/enhanced-capability sections visible for `BIFPLR5_2`.
- Register offsets, access permissions, reset values, and field-level hardware behavior are not visible in this `*_sh_mask.h` range and must be resolved from paired generated offset headers, register specs, or AMDGPU NBIO/PCIe implementation code.
- Runtime consumers of these macros are not visible here; any control-flow descriptions above are inferred from PCIe field names and generated AMD register-header conventions.
