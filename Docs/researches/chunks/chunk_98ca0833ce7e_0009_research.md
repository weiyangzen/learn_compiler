# Chunk Research: chunk_98ca0833ce7e_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 19651-22079

## Scope

This chunk is a data-only slice of the generated NBIO 7.2.0 shift/mask header. It defines C preprocessor constants for register bitfield positions (`__SHIFT`) and masks (`_MASK`) in PCIe/CCIX/ESM and BIFPLR2 PCI configuration-space registers.

The chunk starts inside `BIFPLR1_PCIE_CCIX_HEADER_1`: the first two shifts for `CCIX_VENDOR_ID` and `CCIX_CAP_REV` are immediately before the requested range, while this chunk begins at `CCIX_CAP_LEN`. It then finishes the visible BIFPLR1 CCIX/ESM group, enters the `nbio_pcie0_bifplr2_cfgdecp` address block, and covers BIFPLR2 standard PCI/PCIe capabilities, advanced PCIe capabilities, ESM capability bitmaps, 16 GT equalization, and the start of PCIe margining lane controls. The chunk ends inside `BIFPLR2_LANE_9_MARGINING_LANE_STATUS`, before that register's mask definitions.

There are no functions, structs, enums, inline helpers, runtime statements, or include directives in this requested range. The visible API is 2,168 `#define` constants.

## APIs And Data Defined

- The public macro API follows the generated naming pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift macros encode the field's least-significant bit position as a small hexadecimal integer, for example `BIFPLR2_LINK_STATUS__CURRENT_LINK_SPEED__SHIFT 0x0`.
- Mask macros encode the field's bit coverage in the register, for example `BIFPLR2_LINK_STATUS__NEGOTIATED_LINK_WIDTH_MASK 0x03F0L`.
- The initial BIFPLR1 part covers CCIX extended speed mode metadata: CCIX headers, ESM capability, required/optional capability, ESM status/control, per-lane 20 GT and 25 GT transmit presets for lanes 0-15, and CCIX transition capability/control.
- The BIFPLR2 `cfgdecp` block starts at line 19877 and defines masks for PCI bridge configuration registers: vendor/device IDs, command/status, class/revision, bridge bus numbering, I/O/memory/prefetch windows, ROM base, interrupt line/pin, bridge control, and vendor/adapter/PMI capability registers.
- The BIFPLR2 PCIe capability set includes device/link/slot/root capability, control, and status registers, plus PCIe Capability 2, Device Control/Status 2, Link Capability/Control/Status 2, and Slot 2 registers.
- Message-signaled interrupt and identity capability macros are present for MSI, SSID, and MSI mapping capability/list registers.
- PCIe extended capability macros cover vendor-specific, virtual channel, device serial number, Advanced Error Reporting, secondary PCIe, ACS, multicast, L1 PM substate, DPC, ESM, data link feature, PHY 16 GT, and margining capability blocks.
- Lane-repeated register families appear in regular sequences: PCIe equalization controls for lanes 0-15, 16 GT equalization controls for lanes 0-15, BIFPLR1 CCIX ESM 20 GT/25 GT per-lane presets for lanes 0-15, and margining control/status pairs for lanes 0-9 partially visible in this range.
- `BIFPLR2_PCIE_ESM_CAP_1` through `BIFPLR2_PCIE_ESM_CAP_7` define dense capability bitmaps for ESM data rates from 8.0G through 28.0G, with one bit per 0.1G step in the visible naming.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow indirectly when AMD GPU driver code includes this generated header and uses the constants in register read, write, field extraction, or register-update macros.

Typical consuming flow is:

1. A source file includes the NBIO 7.2.0 register offset header and this matching shift/mask header.
2. Driver code reads or writes a BIFPLR/PCIe register using the generated offset macro from the companion offset header.
3. Field helpers use the `__SHIFT` and `_MASK` constants from this file to compose a field value, extract a field, or update selected bits without disturbing neighboring fields.
4. Hardware state changes through MMIO/config-space access in the consumer; this header only supplies compile-time constants.

Because many registers are capability/status/control pairs, a wrong mask or shift can change driver decisions in later control flow, such as link retraining, power-management feature enablement, AER/DPC handling, ACS/multicast routing, ESM support detection, or PCIe margining handling.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes.
- Its constants describe hardware register layout for BIFPLR1 and BIFPLR2 PCIe-facing NBIO state.
- Consumer-visible hardware state includes PCI command/status bits, bridge window decoding, MSI enablement and message data/address fields, device/link/slot/root status, error-reporting state, virtual-channel resource controls, ACS permissions, multicast controls, L1 PM substate controls, DPC/RP PIO error state, ESM enable/status/capability bitmaps, data link feature state, 16 GT equalization, and PCIe margining controls/status.
- Repeated lane macros are state-indexed by name, not by arrays. Consumers that build per-lane tables rely on exact lane numbers embedded in macro names.
- Several registers expose write-sensitive control/status bits, including command enables, interrupt enables, retrain/control bits, error status/mask/severity bits, DPC software trigger/control, ESM enable/control, and margining command payload fields. This file does not encode access type, side effects, or clear-on-write behavior.

## Dependencies

- This header is generated for AMD NBIO 7.2.0 and must match the corresponding register offset definitions, likely in the companion NBIO 7.2.0 offset header under the same `asic_reg/nbio` tree.
- Consumers depend on AMD register helper macros that pair a register offset with these field masks/shifts, commonly through generated `REG_FIELD`, `REG_GET_FIELD`, `REG_SET_FIELD`, or related bitfield helpers in the AMDGPU/DRM codebase.
- The BIFPLR2 macros mirror PCI/PCIe architectural capability layouts, but their authoritative contract here is the ASIC-generated header, not generic PCI headers.
- The BIFPLR1 CCIX/ESM portion depends on definitions that start before line 19651, especially the beginning of `BIFPLR1_PCIE_CCIX_HEADER_1` and the earlier CCIX capability-list block.
- The margining lane status block depends on lines after 22079 for completion of lane 9 and the later lane entries.
- Semantic interpretation of masks such as DPC trigger reason values, ESM rate support bits, PCIe link speed encodings, and margining command payloads requires PCIe/CCIX specifications or driver code that names the enumerated values; this header only provides bit locations.

## Risks And Invariants

- The primary invariant is exact bitfield fidelity. A one-bit shift or mask error compiles cleanly but can read the wrong status bit or write the wrong control bit in hardware.
- Shift and mask pairs must remain consistent. For a field at shift `n`, the mask must cover the intended width at that position; generated consumers often assume both macros exist and agree.
- Macro names are part of the compile-time API. Token-pasting register helpers can fail to compile if a field name, lane number, speed suffix, or register prefix is changed even when the numeric value is unchanged.
- Repeated per-lane definitions are easy to corrupt by copy/paste. Lane numbers in the register name and field name must match, and the bit positions must remain identical across lanes where the hardware block is uniform.
- The chunk boundaries create false incompleteness if analyzed alone: `BIFPLR1_PCIE_CCIX_HEADER_1` starts before this range, and `BIFPLR2_LANE_9_MARGINING_LANE_STATUS` finishes after this range.
- Several related register families repeat field names across status, mask, severity, syserror, and exception registers. Automated deduplication must preserve register-specific prefixes because identical fields intentionally target different hardware registers.
- Full-width masks such as `0xFFFFFFFFL` and compact low-width masks such as `0xFFFFL`, `0xFF00L`, or `0x0FL` are intentional for raw log, payload, ID, and preset fields; they should not be normalized without checking the generated source.
- Control bits for error handling, DPC, ACS, ESM, and margining can affect link availability or error containment when used by driver code. This header does not document safe programming order, polling requirements, or required read-modify-write rules.

## Unresolved Cross-Chunk References

- Lines before 19651 contain the start of `BIFPLR1_PCIE_CCIX_HEADER_1` and earlier BIFPLR1 CCIX capability-list definitions needed to see the full BIFPLR1 CCIX block.
- Lines after 22079 contain the remaining masks for `BIFPLR2_LANE_9_MARGINING_LANE_STATUS`, subsequent margining lane definitions, and the rest of the generated NBIO header.
- The companion offset header is needed to map these bitfield macros to register addresses.
- Driver call sites that consume these macros are outside this chunk, so exact runtime paths for PCIe initialization, link management, AER/DPC handling, ESM programming, and margining are not visible here.
- Access semantics such as read-only, write-one-to-clear, sticky status, reserved bits, reset values, and required sequencing are not encoded in this chunk and must be recovered from adjacent generated metadata, hardware specifications, or the consumer code.
