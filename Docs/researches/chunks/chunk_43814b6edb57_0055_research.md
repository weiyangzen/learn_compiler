# Chunk Research: chunk_43814b6edb57_0055

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 130447-132856

## Scope

This chunk is a generated-style AMD NBIO 7.7.0 register bitfield mask header slice. It contains C preprocessor constants only: register field `__SHIFT` definitions and `_MASK` definitions grouped by generated `//<register>` comments. There are no functions, structs, enums, variables, branches, loops, or direct hardware accesses in this range.

The slice covers 2,410 source lines, including 2,172 `#define` lines and 236 generated comment lines. It starts inside the mask half of `BIFPLR4_3_SLOT_CAP`, completes the remaining `BIFPLR4_3` slot and subsystem-ID capability fields, then switches at line 130525 to `addressBlock: nbio_pcie1_bifplr5_cfgdecp`. Most of the chunk describes the `BIFPLR5_1` PCI/PCIe configuration and enhanced capability register field surface. It ends inside `BIFPLR5_1_LANE_15_MARGINING_LANE_CNTL`, before that register's final `MARGIN_PAYLOAD_MASK` and before lane 15 margining status.

## APIs And Macro Surface

The exported API surface is a flat macro namespace consumed by AMDGPU register access code and generated register helpers:

- `BIFPLR4_3_<REGISTER>__<FIELD>__SHIFT` and `BIFPLR4_3_<REGISTER>__<FIELD>_MASK` define bit positions and raw masks for the tail of a previous PCIe port/logical-root block.
- `BIFPLR5_1_<REGISTER>__<FIELD>__SHIFT` and `BIFPLR5_1_<REGISTER>__<FIELD>_MASK` define bit positions and raw masks for the `nbio_pcie1_bifplr5_cfgdecp` address block.
- `//BIFPLR*` comments name the register whose fields follow, while the `// addressBlock:` line identifies the generated register address block. These comments do not emit C symbols.

The `BIFPLR4_3` portion visible here covers:

- Slot capability masks such as power controller, MRL sensor, attention/power indicators, hotplug flags, slot power limit value/scale, electromechanical interlock, no-command-completed support, and physical slot number.
- Slot control/status fields for hotplug, attention button, power fault, MRL sensor, presence-detect, command-completed, data-link-state change, controller/indicator control, in-band presence-detect disable, and auto slot power limit disable.
- Slot capability/control/status 2 reserved or in-band presence-detect support fields.
- Subsystem ID capability list and subsystem vendor/device ID fields.

The `BIFPLR5_1` portion includes a broad PCI bridge/root-port style configuration surface:

- Basic PCI configuration fields: vendor/device ID, command/status, revision/class, cache/latency/header/BIST, bus numbering, I/O and memory base/limit windows, prefetchable memory windows, upper base/limit fields, capability pointer, ROM base, interrupt line/pin, and bridge-specific controls.
- Capability-list entries for vendor, PMI, PCIe, MSI, SSID, MSI map, vendor-specific enhanced capability, virtual channel, device serial number, AER, secondary PCIe, ACS, multicast, L1 PM substate, DPC, ESM, Data Link Feature, PCIe PHY 16 GT/s, and PCIe margining.
- Power management and interrupt fields: PMI capability/status-control, MSI enable/multi-message/address/data fields, subsystem IDs, MSI map controls, PME/root controls, and slot/hotplug controls.
- PCIe device/link/slot/root fields: device capability/control/status, link capability/control/status, slot capability/control/status, root control/capability/status, device/link/slot 2 fields, target link speeds, link retraining, bandwidth notification, completion timeout, atomic operations, LTR, OBFF, IDO, emergency power reduction, and in-band presence-detect related bits.
- Virtual channel fields for VC port capabilities, VC arbitration controls/status, and VC0/VC1 resource capabilities, controls, and negotiation status.
- Advanced Error Reporting fields: uncorrectable and correctable error status/mask/severity, ECRC controls, first error pointer, header logs, root error commands/status/source IDs, TLP prefix logs, and downstream port containment/root-port PIO error reporting fields.
- PCIe secondary/enhanced feature fields: link control 3, lane error status, per-lane 8 GT/s equalization controls for lanes 0-15, ACS capability/control, multicast controls and address windows, L1 PM substate capability/control, DPC status/source, ESM capability/control/rate bitmaps, DLF capability/status, PHY 16 GT/s link/parity/equalization fields, and margining port/lane controls/status for lanes 0-15.

## Control Flow

There is no runtime control flow in this chunk. The only operational behavior is compile-time macro substitution. External driver code reads or writes a register value, combines it with a `_MASK`, and uses the matching `__SHIFT` to pack or extract a field.

The generated layout is regular:

1. A register comment identifies the field group.
2. Field `__SHIFT` macros appear in bit-position order.
3. Matching `_MASK` macros follow in the same field order.
4. A new register comment starts the next register group.

Runtime sequencing is implied by the represented hardware features, not implemented here. Outside code may use these fields while configuring PCI bridge apertures, enabling bus mastering or interrupts, programming PCIe link state, managing hotplug and PME, setting MSI message state, enabling ACS or virtual channels, configuring L1 substate/DLF/DPC/ESM features, handling AER status and logs, training/equalizing PCIe lanes, or driving PCIe margining.

## State And Data Semantics

This header owns no mutable software state. The state described by the macros lives in NBIO PCI/PCIe configuration registers for AMD GPU PCIe bridge/root-port logic.

Important state domains visible in this chunk include:

- PCI identity and command state: vendor/device IDs, class/revision fields, I/O and memory access enable, bus master enable, parity/SERR behavior, interrupt disable, and status/error flags.
- Bridge routing state: primary/secondary/subordinate bus numbers, I/O base/limit, memory base/limit, prefetchable memory windows, upper address components, ROM enable/base address, bridge-control behavior, and extension controls.
- PCIe device/link/slot/root state: payload/read-request sizing, relaxed ordering, no-snoop, error-reporting enables, link speed/width, retraining, clock/power-management controls, slot hotplug indicators/status, root PME/error controls, and capability metadata.
- Interrupt and power-management state: PMI support/status/control, PME enable/status, MSI enable/multi-message/address/data fields, extended MSI data fields, subsystem IDs, and MSI mapping.
- Error-reporting state: AER uncorrectable/correctable status, masks, severity, ECRC controls, header/TLP-prefix logs, root error command/status/source IDs, DPC trigger and RP PIO status/mask/severity/system-error/exception controls.
- PCIe feature-extension state: virtual channel negotiation, ACS permissions and redirection controls, multicast address/block/overlay registers, L1 PM substate timers, DLF exchange, ESM supported-rate bitmaps from 8.0G through higher rates, 16 GT/s PHY equalization/parity fields, and per-lane margining controls/status.

Many fields represent hardware status bits, sticky error state, interrupt enables, masks, capability constants, or write-one-to-clear style status. The macros do not encode access mode, reset value, legal enumerations, reserved-bit requirements, side effects, or sequencing constraints.

## Dependencies

The direct language dependency is only the C preprocessor. These constants become useful when paired with:

- The matching NBIO 7.7.0 register address header that defines offsets or indexed addresses for `BIFPLR4_3_*` and `BIFPLR5_1_*` registers.
- AMDGPU/SOC15/NBIO register access helpers that read and write PCIe configuration or NBIO register spaces.
- Local bitfield helper patterns such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32`, `WREG32`, or generated equivalents that expect separate shift and mask constants.
- PCI/PCIe architectural semantics for bridges, capabilities, MSI, PMI, AER, VC, ACS, multicast, L1 PM substates, DPC, DLF, ESM, 16 GT/s PHY training, and lane margining.

This chunk also depends structurally on neighboring chunks because the source file is one large generated header. The macro names in this range assume that register address definitions, earlier field groups, and later field completions remain consistent across adjacent line ranges.

## Risks

- The chunk starts mid-register. `BIFPLR4_3_SLOT_CAP` field shifts and the first `ATTN_BUTTON_PRESENT_MASK` macro are above line 130447, so this slice alone cannot reconstruct the complete slot capability group.
- The chunk ends mid-register. `BIFPLR5_1_LANE_15_MARGINING_LANE_CNTL__LANE_15_MARGIN_PAYLOAD_MASK` and the full `BIFPLR5_1_LANE_15_MARGINING_LANE_STATUS` group continue after line 132856.
- The `BIFPLR5_1` block is highly repetitive and likely mirrors nearby `BIFPLR*` generated blocks. C macros provide no type safety, so call sites can accidentally combine the right-looking field mask with the wrong register address or port prefix.
- Error status, mask, severity, system-error, and exception fields sit near each other with similar names. AER/DPC/RP-PIO code must not confuse status-clearing masks with configuration masks or severity controls.
- Bridge aperture, bus-number, memory-enable, I/O-enable, and bus-master fields affect PCI routing and DMA exposure. Incorrect use can break enumeration or expose unintended address ranges.
- Hotplug, PME, MSI, root error, and DPC fields affect interrupt delivery. Incorrect enable/mask sequencing can lose events, report stale events, or create interrupt storms.
- Link training, equalization, ESM, DLF, 16 GT/s PHY, and margining controls are timing- and hardware-sequence sensitive. The header exposes bit positions only and does not document valid programming order.
- Capability-list `NEXT_PTR`, capability ID, version, and length fields look like normal masks but may be static metadata rather than writable controls.
- Reserved-bit and write-one-to-clear behavior is not represented. Read/modify/write call sites must preserve reserved bits and handle sticky status according to the hardware manual.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `BIFPLR4_3_SLOT_CAP`, including the register comment, all slot capability shift definitions, and the first capability mask, is above line 130447.
- Previous chunks likely contain the larger `BIFPLR4_3` block needed to understand how this tail maps to the rest of that PCIe port's configuration space.
- Next chunk: the end of `BIFPLR5_1_LANE_15_MARGINING_LANE_CNTL`, all `BIFPLR5_1_LANE_15_MARGINING_LANE_STATUS` fields, and any following `BIFPLR5_1` or later address-block definitions continue after line 132856.
- Register address macros are outside this mask header slice; this report cannot map fields to offsets or determine direct versus indirect access paths.
- Runtime users are outside this chunk. Exact flows for bridge-window setup, MSI/PME programming, AER/DPC handling, ACS enabling, L1 PM substates, DLF/ESM/16 GT/s training, and PCIe margining must be resolved in AMDGPU NBIO/PCIe code and hardware documentation.
