# Chunk Research: chunk_d26d2205c18f_0038

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 90523-92932

## Scope

This chunk is a generated AMD NBIO 7.0 register shift/mask header segment. It contains only C preprocessor constants, not executable C functions. The constants describe bit positions and bit masks for PCI/PCIe bridge configuration-space registers in the `BIFPLR1_2` block and the beginning of the next `BIFPLR2_2` block. The chunk exposes 2,176 `#define` macros in the observed range.

The chunk begins inside `BIFPLR1_2_IO_BASE_LIMIT_HI`: the shift definitions for `IO_BASE_31_16` and `IO_LIMIT_31_16` are in the previous chunk, while this chunk starts with their masks. It ends on the `//BIFPLR2_2_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` comment without the associated field macros, which continue in the following chunk.

## APIs And Macro Surface

The public interface here is the macro naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit offset for a register field.
- `<REGISTER>__<FIELD>_MASK` gives the unshifted bit mask for that field.

These macros are intended for inclusion by AMD GPU driver code that reads, writes, or composes NBIO PCIe configuration registers. There are no inline helpers, structs, enums, function declarations, or conditional compilation blocks in this range.

Major `BIFPLR1_2` register groups covered here:

- PCI bridge/common config fields: `CAP_PTR`, `INTERRUPT_LINE`, `INTERRUPT_PIN`, `IRQ_BRIDGE_CNTL`, `EXT_BRIDGE_CNTL`, plus the tail of `IO_BASE_LIMIT_HI`.
- Power management capability fields: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`.
- PCIe base capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `SLOT_CAP`, `SLOT_CNTL`, `SLOT_STATUS`, `ROOT_CNTL`, `ROOT_CAP`, `ROOT_STATUS`.
- PCIe capability version 2 fields: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, `SLOT_STATUS2`.
- MSI/MSI mapping and subsystem fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data fields, `SSID_CAP_LIST`, `SSID_CAP`, `MSI_MAP_*`.
- PCIe extended capability fields: vendor-specific, VC, device serial number, advanced error reporting, secondary PCIe, ACS, multicast, L1 PM substates, DPC, RP PIO, and ESM capability fields.
- Per-lane PCIe equalization fields for lanes 0 through 15.

The `BIFPLR2_2` portion starts at line 92216 with `addressBlock: nbio_pcie0_bifplr2_cfgdecp`. It defines the start of a parallel PCIe bridge/configuration block: vendor/device IDs, command/status, class/revision/header/BIST, bus numbering, I/O/memory/prefetchable windows, interrupt and bridge control, PM/PCIe/device/link/slot/root capability fields, MSI/MSI-map/SSID, vendor-specific, VC, VC0/VC1 resource fields, device serial number fields, and then the heading for AER capability list.

## Control Flow

There is no runtime control flow in this chunk. All behavior is deferred to external driver code that includes this header and uses the constants to pack or unpack hardware register values. The only ordering signal is lexical: comments identify each register, followed by all of its field shift macros and all of its field mask macros.

The chunk's logical progression is:

1. Finish the `BIFPLR1_2_IO_BASE_LIMIT_HI` register from the previous chunk.
2. Define the remainder of the `BIFPLR1_2` PCI/PCIe bridge register fields, including a long ESM capability sequence ending at `PCIE_ESM_CAP_7`.
3. Start `BIFPLR2_2` with a new address block marker and repeat a comparable PCI/PCIe bridge register layout through device serial number.
4. Stop at the next AER enhanced capability-list comment, leaving its shift/mask definitions to the next chunk.

## State And Data Model

This chunk models hardware register state as immutable compile-time constants. Each macro captures one bitfield's position or mask. The state represented includes:

- PCI command/status enable and error bits such as I/O, memory, bus master, SERR, parity, interrupt disable, capability-list presence, and abort/error status.
- PCI bridge resource windows: bus numbers, I/O base/limit, memory base/limit, prefetchable memory base/limit and upper-address fields.
- PCIe capabilities, controls, and status for device, link, slot, and root-port behavior.
- Error reporting state for AER, DPC, RP PIO, ACS, and ESM-related registers.
- MSI/MSI-map addressing and data fields.
- Virtual channel and traffic-class mapping fields.
- L1 PM substate timing/control fields and lane equalization coefficients.

All numeric values use hexadecimal integer literals, usually with an `L` suffix for masks. Shift values are encoded as small hexadecimal offsets. Reserved fields are still represented where the generated register model exposes them.

## Dependencies

Direct dependencies are minimal because this is a pure macro header segment. Its effective dependencies are external:

- Consumers must include this file in a C translation unit or another generated AMD register header.
- Register address definitions are expected in companion NBIO headers, likely with similar `nbio_7_0_*` naming. This chunk only provides field masks/shifts, not register offsets.
- Driver code must know whether it is operating on the `BIFPLR1_2` or `BIFPLR2_2` address block before applying these macros.
- Any code composing field values must apply shifts and masks consistently, typically by shifting a value by the `__SHIFT` amount and then masking with the matching `_MASK`.

## Risks

- Boundary completeness risk: the chunk starts after the `BIFPLR1_2_IO_BASE_LIMIT_HI` shift macros and before only its masks; any merged report must pair this with the previous chunk.
- Boundary completeness risk: the final `BIFPLR2_2_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` heading has no macro definitions in this chunk; the next chunk owns that register's fields.
- Generated-header drift risk: driver code usually relies on exact register names and bit positions matching hardware documentation. A single incorrect mask, suffix, or shift can silently corrupt register programming.
- Name-similarity risk: `BIFPLR1_2` and `BIFPLR2_2` contain many parallel register names. Accidental use of one block's macro with another block's register address may compile but target the wrong hardware function.
- Width risk: masks range from byte-sized fields to full `0xFFFFFFFFL` fields. Consumers must use a wide enough integer type and avoid sign-extension assumptions around `long` width on nonstandard build targets.
- Reserved-field risk: reserved masks such as `SLOT_CAP2`, `SLOT_CNTL2`, and `SLOT_STATUS2` are exposed. Consumers should avoid treating reserved fields as programmable functionality unless hardware documentation explicitly allows it.

## Unresolved Cross-Chunk References

- Previous chunk: required to complete the full `BIFPLR1_2_IO_BASE_LIMIT_HI` field definition, because line 90523 begins with masks after the corresponding shift definitions.
- Earlier chunks: likely contain the beginning of the `BIFPLR1_2` address block, including vendor/device/class/header and bridge-window definitions before `IO_BASE_LIMIT_HI`.
- Following chunk: required to resolve the `BIFPLR2_2_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` field macros introduced by the trailing comment at line 92932.
- Companion generated headers: register offset/address macros are not visible in this chunk, so consumers must combine these masks/shifts with address definitions from other `nbio_7_0` headers.
