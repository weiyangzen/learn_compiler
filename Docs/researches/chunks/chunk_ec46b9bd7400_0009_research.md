# Chunk Research: chunk_ec46b9bd7400_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`  
Line range: 19646-22055

## Scope

This chunk is a generated AMD NBIO 7.0 register field shift/mask header segment. It contains C preprocessor constants only: no functions, structs, inline helpers, executable branches, or runtime data objects. The constants describe PCI/PCIe configuration-space bitfields for BIF port/root-port register blocks.

The range starts in the middle of `BIFPLR2_0_PCIE_TLP_PREFIX_LOG0`, containing only its `TLP_PREFIX_MASK` at line 19646. It then completes the later portion of the `BIFPLR2_0_PCIE` enhanced capability/register field set and transitions at line 20568 into `addressBlock: nbio_pcie0_bifplr3_cfgdecp`. The range ends in the middle of `BIFPLR3_0_PCIE_ESM_CAP_1`, after masks through `ESM_10P3G_MASK`; the rest of that ESM capability register continues in the next chunk.

Major register families visible in this chunk:

- Tail of `BIFPLR2_0_PCIE_TLP_PREFIX_LOG*`, then `BIFPLR2_0_PCIE_SECONDARY_ENH_CAP_LIST`, Gen3 link control, lane error status, lane equalization controls for lanes 0-15, ACS, multicast, L1 PM substates, DPC, RP PIO, and ESM fields.
- Start and most of the PCI/PCIe configuration register set for `BIFPLR3_0`, including standard PCI header fields, bridge bus/base/limit controls, interrupt and bridge controls, PCI PM capability, PCIe capability, device/link/slot/root capability-control-status registers, MSI/SSID/MSI map, vendor-specific capability, VC resources, device serial number, AER, secondary PCIe capability, lane equalization controls, ACS, multicast, L1 PM substates, DPC, RP PIO, and the beginning of ESM.

## APIs

The API surface is the macro namespace exported by this header. Each hardware field is represented by one or both of these generated constants:

- `REGISTER__FIELD__SHIFT` gives the starting bit position for packing or extracting a field.
- `REGISTER__FIELD_MASK` gives the bit mask for selecting the field in a register value.

The visible macro prefixes expose two PCIe logical port/register-block instances:

- `BIFPLR2_0_PCIE_*` macros cover the later enhanced PCIe capability fields for BIFPLR2 instance 0.
- `BIFPLR3_0_*` and `BIFPLR3_0_PCIE_*` macros cover standard PCI configuration and enhanced PCIe capability fields for BIFPLR3 instance 0.

Consumers normally pair these field macros with register offset macros from `nbio_7_0_offset.h` and with AMDGPU register access helpers that perform read/modify/write, masking, shifting, and MMIO or configuration-space access. This chunk does not define register addresses, field value enums, access methods, reset defaults, or programming sequences.

## Control Flow

There is no executable control flow. The logical flow is the generated register order:

1. Finish the BIFPLR2 PCIe AER/TLP prefix area and define later BIFPLR2 enhanced capability blocks.
2. Define repeated per-lane equalization controls for BIFPLR2 lanes 0-15.
3. Define BIFPLR2 access control, multicast, L1 PM substate, DPC, RP PIO, and ESM fields.
4. Begin the `nbio_pcie0_bifplr3_cfgdecp` address block and define BIFPLR3 standard PCI header, bridge, power-management, PCIe capability, MSI, VC, AER, secondary PCIe, lane, DPC, RP PIO, and early ESM fields.

Within each register comment, macros generally list all `__SHIFT` constants first and the matching `_MASK` constants second. The repeated lane and error-reporting groups are mechanically parallel; driver code depends on macro names matching the generated hardware database, not on any local procedural relationship in this header.

## State

The state represented here is hardware register state, exposed as bit positions and masks:

- PCIe error logging and AER state: TLP prefix logs, uncorrectable/correctable error status, masks, severity controls, header logs, root error command/status, and source IDs.
- Link training and lane state: link control 2/3, link status, lane error status, and per-lane equalization presets and hints for lanes 0-15.
- PCI configuration and bridge state for BIFPLR3: vendor/device IDs, command/status, class/revision, cache/latency/header/BIST, secondary/subordinate bus numbers, I/O and memory windows, prefetchable base/limit, interrupt line/pin, and bridge controls.
- Power and capability state: PCI PM capability/status-control, PCIe device/link/slot/root capability and control/status registers, L1 PM substate capability/control, and MSI/MSI-map/SSID fields.
- Isolation and routing state: ACS source validation, translation blocking, peer-to-peer redirect/completion redirect, upstream forwarding, egress control, direct translation, and multicast address/receive/block/overlay BAR fields.
- Fault containment and root-port PIO state: DPC capability/control/status/source ID fields and RP PIO status, mask, severity, system-error, exception, header log, implementation-specific log, and prefix log fields.
- ESM state: capability list/header/status/control fields and bitmaps for supported equalization/speed margining data-rate points. BIFPLR2 contains ESM capability bitmaps through `ESM_CAP_7`; BIFPLR3 begins ESM and only partially covers `ESM_CAP_1` in this chunk.

State transitions such as enabling command bits, clearing error status, masking interrupts, initiating DPC, acknowledging events, or changing link/power settings are not implemented here. The header only exposes the bit layout used by external driver code and hardware-specific sequencing.

## Dependencies

The visible dependencies are generated-name and hardware-contract dependencies:

- Register offsets are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h` or related generated NBIO headers.
- AMDGPU NBIO/PCIe code must use the same `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention to compose values for register access helpers.
- PCI/PCIe architectural definitions provide semantic meaning for standard fields such as `COMMAND`, `STATUS`, bridge windows, MSI, PCI PM, device/link/slot/root capabilities, AER, ACS, DPC, L1 PM substates, VC, and ESM.
- Hardware-generated register databases define the exact bit positions and masks for AMD-specific/vendor-specific fields and for BIFPLR2/BIFPLR3 instance mapping.
- Adjacent chunks are required for complete first and last register definitions, plus the earlier BIFPLR2 standard/PCIe fields and later BIFPLR3 ESM capability fields.

## Risks And Edge Cases

- The chunk begins with only `BIFPLR2_0_PCIE_TLP_PREFIX_LOG0__TLP_PREFIX_MASK`; the corresponding register comment and shift macro are outside this line range.
- The chunk ends before `BIFPLR3_0_PCIE_ESM_CAP_1` is complete. Any report or generated map limited to this chunk would miss later masks in the same register and the following `ESM_CAP_2+` registers.
- `BIFPLR2_0` and `BIFPLR3_0` groups are similar but instance-specific. Accidentally combining a BIFPLR2 field mask with a BIFPLR3 offset, or the reverse, would compile but target the wrong logical PCIe port/register block.
- Many masks are narrow 16-bit PCI configuration fields while others are full 32-bit fields. Call sites must preserve the intended access width and avoid assuming every mask is a 32-bit MMIO register mask.
- Several fields are status, clear, mask, severity, system-error, or exception bits for AER/DPC/RP PIO. The header does not identify read-only versus write-one-to-clear behavior; misuse can lose error state or leave errors unacknowledged.
- Multi-bit fields such as link speed/width, device type, completion timeout, VC arbitration tables, L1 timing/scale fields, and ESM data-rate controls accept only hardware-defined encoded values. The masks alone cannot validate those values.
- Repeated per-lane equalization definitions make off-by-one lane mistakes easy. The lane number is encoded only in the macro name.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `BIFPLR2_0_PCIE_TLP_PREFIX_LOG0` and earlier BIFPLR2 PCI/PCIe configuration and AER definitions.
- The following chunk contains the rest of `BIFPLR3_0_PCIE_ESM_CAP_1` and later BIFPLR3 ESM capability bitmaps/control fields.
- The complete address-block context for BIFPLR2 is established before this chunk; this range only shows the BIFPLR3 address-block transition.
- Register offset macros, register access helper code, and any field value enumerations are outside this `*_sh_mask.h` chunk.
- Higher-level AMDGPU code that sequences PCIe link training, power management, ACS/multicast setup, AER/DPC handling, RP PIO error reporting, and ESM programming is not visible here.
