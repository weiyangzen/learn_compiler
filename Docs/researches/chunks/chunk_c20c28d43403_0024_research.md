# Chunk Research: chunk_c20c28d43403_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 56635-59036

## Scope

This chunk is a generated AMD NBIO 7.0 register shift/mask header slice. It contains 2,182 `#define`s: 1,088 `REGISTER__FIELD__SHIFT` constants and 1,094 `REGISTER__FIELD_MASK` constants, plus 216 `//` grouping comments. There are no functions, types, executable statements, includes, or conditionals in the requested range.

The range starts in the middle of `BIFPLR1_1_PCIE_ESM_CAP_6`, showing only later mask definitions for ESM rates `23P6G` through `24P9G`, then includes the full visible `BIFPLR1_1_PCIE_ESM_CAP_7` group. It then switches to address block `nbio_pcie0_bifplr2_cfgdecp`, where it defines the full `BIFPLR2_1` PCI/PCIe bridge configuration field map from base PCI header registers through advanced PCIe extended capabilities and ESM capability bitmaps. The final part starts address block `nbio_pcie0_bifplr3_cfgdecp` and covers the beginning of the analogous `BIFPLR3_1` field map through `BIFPLR3_1_DEVICE_CNTL2__LTR_EN__SHIFT`; that final register continues after the chunk.

## APIs And Data Contract

The API surface is the set of preprocessor constants consumed by AMD GPU register helper macros. For each visible field, the header exposes:

- `REGISTER__FIELD__SHIFT`: low-bit position of the field within the register.
- `REGISTER__FIELD_MASK`: already-positioned mask for the field.

The naming contract is textual as well as numeric. Consumers normally pass register and field tokens to token-pasting helpers; those helpers expect exactly this `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling. Representative groups include:

- `BIFPLR2_1_COMMAND__MEM_ACCESS_EN__SHIFT` and `_MASK`, defining classic PCI command bits.
- `BIFPLR2_1_DEVICE_CNTL__MAX_PAYLOAD_SIZE__SHIFT` and `_MASK`, defining PCIe device-control payload sizing.
- `BIFPLR2_1_LINK_CNTL2__TARGET_LINK_SPEED__SHIFT` and `_MASK`, defining Gen-speed target selection metadata.
- `BIFPLR2_1_PCIE_UNCORR_ERR_STATUS__*` and sibling mask/severity groups, defining Advanced Error Reporting field positions.
- `BIFPLR2_1_PCIE_LANE_0_EQUALIZATION_CNTL` through `BIFPLR2_1_PCIE_LANE_15_EQUALIZATION_CNTL`, defining per-lane equalization fields.
- `BIFPLR3_1_DEVICE_CAP2__LTR_SUPPORTED__SHIFT` and `_MASK`, defining a PCIe capability bit for the next BIFPLR instance.

This chunk does not define register addresses. It only defines field layout. Address or index constants must come from paired NBIO register offset/address headers.

## Register Families Covered

The opening lines complete part of the previous `BIFPLR1_1` ESM capability bitmap:

- Tail masks for `BIFPLR1_1_PCIE_ESM_CAP_6`, covering supported ESM speeds from `23P6G` to `24P9G`.
- Full `BIFPLR1_1_PCIE_ESM_CAP_7`, covering `25P0G` through `28P0G` speed bits with paired shifts and masks.

The `BIFPLR2_1` address block is the primary content of the chunk. It includes:

- PCI bridge header fields: vendor/device ID, command/status, revision/class code, cache-line/latency/header/BIST, bus numbering, I/O and memory base/limit registers, interrupt line/pin, bridge controls, and secondary status.
- Power management capability fields: PM capability list pointer, capability attributes, PME support/status, data scale/select, bridge extension, and B2/B3 behavior.
- PCIe capability fields: device, link, slot, root, and PCIe 2.0 capability/control/status registers, including payload size, read request size, ASPM, retrain/link status, hotplug/slot controls, PME root status, completion timeout, ARI, atomic ops, IDO, LTR, OBFF, link speed, equalization, and slot status fields.
- MSI and subsystem ID capability fields, plus MSI mapping address and capability metadata.
- Vendor-specific and virtual-channel extended capability fields, including VC0/VC1 resource capability, control, status, TC-to-VC mapping, VC enable, and arbitration fields.
- Device serial number extended capability fields.
- Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER control, header logs, root error command/status, error source IDs, and TLP prefix logs.
- PCIe secondary capability fields: link control 3, lane error status, and lane 0 through lane 15 equalization controls.
- ACS and multicast capability fields, including source validation, translation blocking, redirect controls, direct translated P2P, Egress Control Vector, multicast address/receive/block/overlay BAR fields.
- L1 PM substate fields for ASPM L1.1/L1.2, common-mode restore time, T-power-on, enable bits, threshold, and scale/value controls.
- Downstream Port Containment and RP PIO fields, including DPC capabilities, enable/control/status, trigger reason, interrupt status, error source, PIO status/mask/severity/sys-error/exception, header logs, implementation-specific log, and prefix logs.
- ESM capability list/header/status/control plus ESM capability bitmaps 1 through 7, covering speed support fields from low ESM ranges through `28P0G`.

The `BIFPLR3_1` address block begins near the end and repeats the same structural PCI/PCIe bridge register layout for another PLR instance:

- Base PCI bridge header fields through bridge controls.
- PM and PCIe capability fields through device/link/slot/root capabilities and status.
- `BIFPLR3_1_DEVICE_CAP2` in full, followed by the first shift definitions of `BIFPLR3_1_DEVICE_CNTL2`.

## Control Flow

There is no local control flow. Runtime behavior is created elsewhere when driver code includes this header and uses these constants in register reads, writes, or read-modify-write operations.

Typical external flow is:

1. Driver code selects an NBIO/BIF/PCIe register address for a specific PLR instance.
2. A register helper expands a register/field token into this header's shift and mask constants.
3. The helper packs, extracts, sets, clears, or tests the relevant bitfield.
4. Hardware state changes in the NBIO PCIe bridge, link, slot, AER, DPC, VC, ACS, multicast, L1 PM, or ESM block.

The chunk does not express ordering, locks, polling loops, reset timing, write-one-to-clear behavior, or hardware ownership. Those rules must be implemented by callers or defined in hardware documentation.

## State And Semantics

The state represented here is hardware register layout, not software storage. Each macro describes a bit position or mask in a PCI/PCIe configuration or extended capability register.

Several visible field families imply distinct hardware semantics:

- Command and bridge-control bits gate I/O, memory, bus mastering, SERR, interrupt disable, VGA/ISA routing, parity handling, and bridge retry behavior.
- Status and error fields expose interrupt state, target/master aborts, parity/system errors, correctable and uncorrectable PCIe errors, DPC trigger state, RP PIO exceptions, and PME state.
- Device and link control fields affect PCIe payload size, read request size, relaxed ordering, no-snoop, common clock, retraining, link disable, ASPM/power management, speed targeting, compliance mode, de-emphasis, LTR, OBFF, ARI, atomic operations, and IDO behavior.
- Slot and root fields model hotplug, power controller/indicator, attention button, presence detect, electromechanical interlock, DL state change, PME requestor/status, and root error signaling.
- VC, ACS, and multicast fields model traffic-class mapping, virtual-channel enable/negotiation, P2P redirect and completion redirect policy, translated/untranslated multicast handling, and overlay BAR address composition.
- AER, DPC, and RP PIO fields are diagnostic and containment-related; some are likely sticky or write-one-to-clear in hardware, but that access policy is not encoded by mask macros.
- ESM capability fields are dense capability bitmaps where each named speed bit maps one-to-one to a single mask bit.

Field widths vary from single-bit flags to full 32-bit logs such as `PCIE_HDR_LOG*`, `PCIE_TLP_PREFIX_LOG*`, and RP PIO log registers. Multi-bit masks rely on callers supplying values that fit the field width before shifting and masking.

## Dependencies

This chunk depends on the rest of `nbio_7_0_sh_mask.h` for file-level include guards, licensing, earlier register groups, and later continuation of `BIFPLR3_1` definitions. It also implicitly depends on generated NBIO address/offset headers that provide the actual register locations corresponding to these shift/mask names.

Expected consumers are AMD GPU register-access helpers that use token-pasting conventions, such as `REG_GET`, `REG_SET`, `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32`, `RREG32`, or related AMDGPU/NBIO helper layers. The exact caller set is outside this chunk, but the macro naming pattern is designed for those helper APIs.

The visible register names mirror standard PCI and PCIe capability structures, so callers also depend on PCIe architectural semantics for fields such as command/status, PM capability, MSI, AER, ACS, DPC, L1 PM substates, link control/status, root status, and virtual channels.

## Risks And Edge Cases

- The chunk begins mid-register in `BIFPLR1_1_PCIE_ESM_CAP_6`; earlier shifts and masks for that register are outside the requested range.
- The chunk ends mid-register in `BIFPLR3_1_DEVICE_CNTL2`; remaining shift definitions and all masks for that register are outside the requested range.
- These are generated constants with no local validation. A wrong mask, shift, or token name can compile cleanly while corrupting adjacent hardware bits at runtime.
- The `L` suffix is used on mask constants. Consumers should use integer types wide enough for 32-bit masks such as `0x80000000L` and `0xFFFFFFFFL`, especially on environments where `long` width assumptions matter.
- Reserved fields are explicitly represented in some capability/status registers. Callers should preserve reserved bits unless the hardware specification says otherwise.
- Many error/status fields may be sticky or write-one-to-clear, but this header does not distinguish read-only, write-only, self-clearing, sticky, or W1C behavior.
- Link control, DPC, AER, VC, ACS, multicast, L1 PM, and ESM fields can have sequencing or enablement dependencies not expressed here. Treating fields as independent toggles can cause link instability, incorrect containment behavior, or broken PCIe capability negotiation.
- Per-lane equalization macros are replicated for lanes 0 through 15. Off-by-one lane selection in consumer code would still expand to valid macros but affect the wrong lane.
- `BIFPLR2_1` and `BIFPLR3_1` groups are structurally similar. Copy/paste or token-generation errors can silently select the wrong PLR instance.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the `BIFPLR1_1_PCIE_ESM_CAP_6` group header and its earlier field definitions, including lower ESM speed bits from `22P0G` through `23P5G`.
- The next chunk is needed for the rest of `BIFPLR3_1_DEVICE_CNTL2`, including `OBFF_EN`, `END_END_TLP_PREFIX_BLOCKING`, and all corresponding masks, plus subsequent `BIFPLR3_1` PCIe capability groups.
- Address definitions are not present in this chunk. The paired NBIO 7.0 offset/address headers are needed to map these fields to actual register addresses.
- Runtime users are outside this range. The chunk alone cannot prove which fields are read-only, write-one-to-clear, protected by locks, shadowed, or sequenced during NBIO/PCIe initialization.
- The hardware register generator and authoritative NBIO/PCIe specification are not visible here, so detailed semantics beyond field names, shifts, masks, and standard PCIe meanings remain externally defined.
