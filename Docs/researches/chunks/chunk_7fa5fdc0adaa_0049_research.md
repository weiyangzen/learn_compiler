# Chunk Research: chunk_7fa5fdc0adaa_0049

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 116669-119083

## Scope

This chunk is a generated AMD NBIO 7.2.0 shift/mask header segment for the `nbio_pcie0_bifplr3_cfgdecp` address block, which starts at line 116643 just before this range. The requested lines contain 2,415 source lines: 2,168 `#define` macros and 247 register comment anchors. There are no functions, structs, enums, variables, includes, or executable statements in the chunk.

The visible range is entirely within the `BIFPLR3_1_*` PCI/PCIe register family. It starts at the tail of `BIFPLR3_1_COMMAND`, where only the final command masks are visible, then covers most of the `BIFPLR3_1` PCI bridge configuration and PCIe capability/extended-capability field map. It ends inside `BIFPLR3_1_ESM_LANE_11_EQUALIZATION_CNTL_20GT`, before that register's mask macros appear.

## APIs And Macro Surface

The exported API is a compile-time preprocessor contract. Each hardware field is represented by constants following the AMDGPU register-helper naming convention:

- `REGISTER__FIELD__SHIFT` gives the field bit offset.
- `REGISTER__FIELD_MASK` gives the already-positioned bit mask.

The chunk's visible macro groups include:

- Tail of `BIFPLR3_1_COMMAND` masks: AD stepping, SERR, fast back-to-back, and interrupt-disable masks. The earlier shift definitions and lower command masks are in the previous chunk.
- Standard PCI bridge/header fields: `STATUS`, revision/program/class IDs, cache/latency/header/BIST, primary/secondary/subordinate bus numbers, I/O and memory base/limit windows, prefetchable memory upper/base/limit fields, ROM base, interrupt line/pin, bridge control, vendor capability, subsystem ID, and power-management capability/status/control fields.
- PCIe capability registers: capability list/header, device capability/control/status, link capability/control/status, slot capability/control/status, root control/capability/status, and second-generation device/link/slot capability/control/status fields.
- MSI and identification capability fields: MSI list/message control, MSI address/data registers, SSID capability, and MSI mapping capability/control.
- Vendor-specific and virtual-channel extended capabilities: vendor-specific headers/payload words, VC capability/control/status, port VC capability/control/status, and VC0/VC1 resource capability/control/status.
- Device serial number and Advanced Error Reporting fields: serial-number dwords, AER capability header, uncorrectable/correctable error status/mask/severity, AER control, TLP header logs, root error command/status, error source ID, and TLP prefix logs.
- PCIe secondary, link equalization, ACS, multicast, L1 PM substates, DPC, and root-port PIO capability groups.
- ESM-related PCIe and CCIX capability groups: `PCIE_ESM_*` capability/header/status/control and dense capability bitmaps; data-link feature and 16GT PHY/link status/equalization fields; margining enhanced capability and lane 0-15 margining control/status; CCIX capability/header/ESM control/status/required/optional capability fields.
- Per-lane equalization presets: standard PCIe equalization lane controls for lanes 0-15, 16GT lane controls for lanes 0-15, and 20GT ESM lane equalization controls from lanes 0 through the first two shift definitions of lane 11.

These macros are the field-level API consumed by register access helpers. The companion offset header provides register locations such as `regBIFPLR3_1_COMMAND`, `regBIFPLR3_1_PCIE_ESM_CAP_*`, `regBIFPLR3_1_PCIE_CCIX_*`, and `regBIFPLR3_1_ESM_LANE_11_EQUALIZATION_CNTL_20GT`.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is the generated register-layout order:

1. Complete the tail of the `BIFPLR3_1_COMMAND` field masks.
2. Define PCI bridge/header configuration-space fields.
3. Define PCIe base capability fields.
4. Define PCIe extended capabilities: MSI, vendor-specific, VC, serial number, AER, secondary link/equalization, ACS, multicast, L1 PM substates, DPC, and root-port PIO.
5. Define high-speed link features: ESM capability bitmaps, data-link features, 16GT PHY/equalization, margining, CCIX ESM, and 20GT per-lane equalization presets.

Runtime behavior is external to this header. Driver code includes the header, reads or writes registers, and uses these constants with helpers such as `REG_GET_FIELD` and `REG_SET_FIELD` to isolate specific bits.

## State Represented

The chunk describes hardware register state, not software-owned storage. Visible state classes include:

- PCI bridge configuration state: command/status bits, class/revision IDs, bus numbering, memory and I/O windows, bridge control, interrupt line/pin, ROM base, and subsystem IDs.
- Power-management and MSI state: PM capability/status/control fields, MSI enable/multiple-message/64-bit capability, MSI message addresses/data, and MSI mapping controls.
- PCIe device/link/slot/root state: payload/read-request sizing, error-reporting enables, FLR support, link speed/width/training, ASPM/clock/power management controls, hot-plug and slot events, root PME and SERR controls.
- PCIe extended error state: AER correctable and uncorrectable status bits, masks, severity bits, ECRC controls, first-error pointer, root error reporting, source IDs, TLP header logs, and prefix logs.
- Link equalization and high-speed PHY state: link speed support, target speed, compliance controls, equalization completion/phase status, lane preset/hint fields, 16GT equalization presets, 20GT ESM lane DSP/USP TX presets, and CCIX/ESM data-rate selection.
- Isolation and routing features: ACS capability/control bits, virtual-channel resource controls, multicast address/receive/block/overlay fields, DPC trigger/status/error-source fields, and root-port PIO status/mask/severity/system-error/exception classes.
- Low-power and margining state: L1 PM substates, T_POWER_ON settings, margining port capability/status, and per-lane margining receiver/type/usage/payload control/status fields.

Some registers are packed aliases in PCI configuration space. For example, the offset header shows several logical field groups sharing offsets, so consumers must combine the correct register address with the correct field mask.

## Dependencies

This chunk depends on the surrounding generated AMD register infrastructure:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` supplies the `regBIFPLR3_1_*` register offsets and base indexes. This chunk only supplies field shifts and masks.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes `nbio/nbio_7_2_0_sh_mask.h` with the matching offset header, making it a visible C consumer for NBIO 7.2 generated register definitions.
- AMDGPU register helper macros depend on exact generated names. A field helper can derive `BIFPLR3_1_LINK_STATUS__CURRENT_LINK_SPEED_MASK` and `BIFPLR3_1_LINK_STATUS__CURRENT_LINK_SPEED__SHIFT` only if the naming pattern remains intact.
- Hardware semantics are inherited from PCI/PCIe/CCIX concepts and AMD's register database. The header does not encode access permissions, reset values, side effects, or ordering requirements.

## Risks

- Boundary truncation risk: line 116669 starts after the `BIFPLR3_1_COMMAND` comment and shift definitions, and line 119083 stops before the `BIFPLR3_1_ESM_LANE_11_EQUALIZATION_CNTL_20GT` masks.
- Generated-header drift risk: shifts and masks must match the ASIC register database and offset header exactly. Manual edits can silently corrupt low-level PCIe/NBIO programming.
- Register-width risk: the chunk mixes 8-bit, 16-bit, and 32-bit fields. Consumers must use the correct register width and access path for PCI config, extended capability, and MMIO-style register accesses.
- Packed-name risk: fields in mask registers naturally produce names like `..._MASK_MASK`. This is generated convention, not necessarily duplication, but text-based tooling can misclassify it.
- Reserved-bit risk: several groups define full reserved masks, such as `DEVICE_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, and optional capability placeholders. Writes should preserve reserved bits unless the programming guide says otherwise.
- Dense bitmap risk: ESM capability registers enumerate many 0.1 GT/s-style data-rate bits across `PCIE_ESM_CAP_1` through `CAP_7`. A one-bit generator or transcription mismatch would report the wrong supported rate.
- Repetition risk: lane equalization and margining blocks repeat across lanes 0-15 and across 16GT/20GT groups. Copy/paste or generator drift between lanes is difficult to detect by visual review alone.
- Control/status pairing risk: many capability groups pair status, mask, severity, command, and control registers with very similar names. Using a status mask where a control bit is expected, or vice versa, can break error handling or link training.

## Unresolved Cross-Chunk References

- Previous chunk must provide the beginning of `BIFPLR3_1_COMMAND`, including its register comment, all shift definitions, and lower masks through `PARITY_ERROR_RESPONSE_MASK`.
- Earlier file context outside this chunk provides the file guard, license, and prior address blocks before `nbio_pcie0_bifplr3_cfgdecp`.
- Next chunk must complete `BIFPLR3_1_ESM_LANE_11_EQUALIZATION_CNTL_20GT` by adding the DSP/USP 20GT preset masks, then continue lanes 12-15, the 25GT lane equalization blocks, and following CCIX transfer capability/control fields.
- Runtime call paths that actually program these `BIFPLR3_1` fields are not visible in this header chunk. The whole-file merge should connect these masks to offset-header entries and any AMDGPU PCIe/NBIO logic that reads or writes them.
- Access type, reset value, write-one-to-clear behavior, and hardware side effects cannot be proven from this generated mask header alone; those require the register database, hardware documentation, or consumer code analysis.
