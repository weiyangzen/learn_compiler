# Chunk Research: chunk_2da69ec505a3_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 22080-24508

## Scope

This chunk is a generated AMD NBIO 7.2.0 register bitfield mask header segment. It contains C preprocessor constants only: 2,168 visible `#define` entries in the requested line range, split into 1,082 `__SHIFT` constants and 1,086 `_MASK` constants. There are no functions, structs, enums, executable statements, local includes, or runtime side effects in this chunk.

The range starts inside the `BIFPLR2_LANE_9_MARGINING_LANE_STATUS` register block with the final four mask definitions. It then completes the tail of the `BIFPLR2` PCIe margining and CCIX/ESM field area, crosses an address-block comment at line 22428 into `nbio_pcie0_bifplr3_cfgdecp`, and defines most of the `BIFPLR3` PCI/PCIe configuration-space capability map through `BIFPLR3_LANE_2_MARGINING_LANE_STATUS`.

## APIs And Exported Surface

The public API is a macro namespace for register field packing and extraction:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for that field.

The visible `BIFPLR2` surface covers:

- PCIe lane margining control/status for lanes 10-15, plus the tail masks for lane 9 status. Each lane uses the repeated fields `RECEIVER_NUMBER`, `MARGIN_TYPE`, `USAGE_MODEL`, and `MARGIN_PAYLOAD`, with matching status fields.
- CCIX capability headers and payloads: `BIFPLR2_PCIE_CCIX_CAP_LIST`, `HEADER_1`, `HEADER_2`, `CAP`, required/optional ESM capabilities, ESM status, ESM control, transfer capability, and transfer control.
- CCIX/ESM equalization controls for lanes 0-15 at 20GT and 25GT. Each per-lane register exposes downstream-port and upstream-port transmit preset fields.

The visible `BIFPLR3` surface covers a PCI bridge/root-port style configuration namespace:

- Standard PCI config header fields: vendor/device IDs, command/status, revision/class code fields, cache-line/latency/header/BIST, secondary/subordinate bus numbering, I/O and memory base/limit fields, prefetchable base/limit upper fields, ROM base, capability pointer, interrupt fields, bridge control, and extended bridge control.
- Vendor, adapter, power management, PCIe, MSI, SSID, MSI-map, vendor-specific, virtual-channel, and device-serial-number capability blocks.
- PCIe device/link capability, control, and status groups: `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus PCIe capability version 2 groups `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- Advanced Error Reporting groups: uncorrectable/correctable status, masks, severities, AER capability/control, header logs, root error command/status, error source ID, and TLP prefix logs.
- Secondary PCIe, lane equalization, ACS, multicast, L1 PM substate, Downstream Port Containment, root-port PIO, ESM, Data Link Feature, 16GT PHY, and PCIe margining capability blocks.

## Control Flow

There is no C control flow in this chunk. The only ordering is declarative and follows the generated hardware register layout:

1. Complete the remaining `BIFPLR2` lane margining status/control macros and CCIX/ESM capability macros.
2. Begin the `BIFPLR3` address block at line 22428.
3. Define standard PCI configuration fields, then PCIe base capabilities, then extended PCIe capabilities.
4. Continue through repeated per-lane blocks for equalization, 16GT PHY equalization, and margining.

All runtime behavior is supplied by external AMDGPU/NBIO code that includes this header and combines these constants with register-address macros and MMIO/config-space access helpers.

## State And Data Model

This chunk models hardware register state indirectly. It does not allocate, own, or mutate software state.

Important state domains represented here include:

- PCI command/status and bridge state: I/O and memory enable, bus mastering, parity/SERR handling, capability-list presence, bridge bus windows, interrupt line/pin, and bridge control bits.
- PCIe device/link negotiation and control state: payload size, read request size, error reporting enables, relaxed ordering, no-snoop, FLR initiation, link speed/width, ASPM, retraining, slot clock, bandwidth notification, target link speed, compliance, equalization requests, and negotiated link status.
- Interrupt and MSI state: MSI capability metadata, enablement, multiple-message fields, address/data payload fields, and MSI-map support.
- Error reporting state: AER uncorrectable/correctable status, masks, severity classification, ECRC controls, header/TLP prefix logs, root error status, DPC controls/status, and root-port PIO masks/severity/sys-error/exception fields.
- Power and low-power state: PMI capability/status/control, L1 PM substate capabilities and controls, common-mode restore timing, power-on timing, LTR L1.2 thresholds, and PME-related fields.
- Lane training and margining state: per-lane 8GT/16GT equalization controls, 16GT link equalization status/parity mismatch fields, margining port readiness, and per-lane margining request/status fields.
- ESM/CCIX state: ESM data rates, calibration and enable controls, PHY reach/retimer/timeout selections, ESM capability bitmaps, CCIX capability headers, ESM required/optional capability fields, current data-rate status, and CCIX transfer support/control.
- PCIe extended feature state: ACS capabilities/control, multicast controls and address windows, virtual-channel resource capabilities/control/status, data-link feature exchange, and vendor-specific extended capability headers.

Masks use the generated `L` suffix and are intended for register-width integer operations. Some masks occupy high bits such as bit 31, so callers should preserve the existing unsigned register access and bitfield idioms used by the driver.

## Dependencies

- The include guard, file-level provenance, and earlier generated context for `nbio_7_2_0_sh_mask.h` are outside this chunk.
- This file supplies field shifts and masks only. Register offsets/addresses are expected from matching NBIO 7.2.0 offset headers or other generated ASIC register headers.
- Consumers are expected to be Linux AMDGPU/NBIO code using MMIO or PCI config-space access helpers with these generated constants.
- Semantic interpretation depends on AMD NBIO/PCIe/CCIX hardware documentation and on PCI/PCIe capability specifications. This chunk does not encode read-only, write-one-to-clear, sticky, firmware-owned, or sequencing rules.
- The address-block transition at line 22428 shows the `BIFPLR3` macros belong to `nbio_pcie0_bifplr3_cfgdecp`; preceding `BIFPLR2` macros belong to an earlier address block defined outside the requested range.

## Risks And Review Notes

- This is generated hardware contract data. Manual edits are high risk because a wrong mask or shift can compile cleanly while causing incorrect PCIe capability reporting, broken link training, bad error handling, or unintended control writes.
- The range begins mid-register. `BIFPLR2_LANE_9_MARGINING_LANE_STATUS` is incomplete here; only its masks are visible.
- The range ends cleanly after `BIFPLR3_LANE_2_MARGINING_LANE_STATUS`, but the margining lane series clearly continues after this chunk for later lanes.
- Many blocks are mechanically repeated across lanes 0-15 and across speeds such as 16GT, 20GT, and 25GT. These are efficient to audit by pattern, but generator or copy drift in one lane could be hard to spot in normal code review.
- Similar register names appear under `BIFPLR2` and `BIFPLR3`. The prefix is the main namespace boundary; accidental prefix substitution would target a different PCIe logical register block.
- Operationally sensitive fields are present, including `INITIATE_FLR`, `RETRAIN_LINK`, DPC controls, AER masks/severity, ACS control, L1 PM substate control, ESM calibration/enable, CCIX ESM controls, and lane margining/equalization controls. Consumers must respect hardware sequencing and access semantics outside this header.

## Unresolved Cross-Chunk References

- Previous chunk: contains the `//BIFPLR2_LANE_9_MARGINING_LANE_STATUS` comment and its `__SHIFT` definitions before the first visible masks at lines 22080-22083.
- Previous chunk or earlier context: contains the address-block comment and earlier `BIFPLR2` capability and lane margining definitions for lanes before the visible tail.
- Next chunk: likely continues `BIFPLR3` PCIe margining lane control/status definitions beginning with lane 3 and the remaining lanes.
- Other generated headers: matching offset/address definitions for these field masks are not present in this chunk.
- External driver code and hardware documentation are required to determine actual read/write permissions, reset defaults, side effects, firmware ownership, and required sequencing for each field.
