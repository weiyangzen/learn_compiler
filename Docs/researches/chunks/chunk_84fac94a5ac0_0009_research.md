# Chunk Research: chunk_84fac94a5ac0_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 19747-22188

## Scope

This chunk is a middle slice of the generated AMD NBIO 7.7.0 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, include directives, or include-guard boundaries are visible in this range.

The range defines 2,162 `#define` entries grouped by 278 register-comment blocks. The generated macro convention is `REGISTER__FIELD__SHIFT` for low bit positions and `REGISTER__FIELD_MASK` for packed field masks. These constants are compile-time API surface for NBIO PCIe bridge and PCIe extended-capability programming; the matching register addresses live in `nbio_7_7_0_offset.h`.

## APIs And Data Defined

The first visible lines finish part of the `BIFPLR1` PCIe lane-margining and CCIX/ESM area:

- The chunk starts inside `BIFPLR1_LANE_13_MARGINING_LANE_STATUS`, exposing the remaining status shift/mask fields for lane 13 margining status.
- It then defines complete `BIFPLR1_LANE_14_MARGINING_LANE_CNTL`, `BIFPLR1_LANE_14_MARGINING_LANE_STATUS`, `BIFPLR1_LANE_15_MARGINING_LANE_CNTL`, and `BIFPLR1_LANE_15_MARGINING_LANE_STATUS` field macros. These use the repeated margining layout: receiver number at bits 0-2, margin type at bits 3-5, usage model at bit 6, and payload at bits 8-15.
- It defines `BIFPLR1_PCIE_CCIX_CAP_LIST`, `BIFPLR1_PCIE_CCIX_HEADER_1`, `BIFPLR1_PCIE_CCIX_HEADER_2`, `BIFPLR1_PCIE_CCIX_CAP`, `BIFPLR1_PCIE_CCIX_ESM_REQD_CAP`, `BIFPLR1_PCIE_CCIX_ESM_OPTL_CAP`, and `BIFPLR1_PCIE_CCIX_ESM_STATUS` field macros. These describe CCIX capability list/header metadata, ESM support bits for 2.5/5/8/16/20/25 GT rates, optional capability reserved bits, current data rate, and calibration-complete status.
- It defines `BIFPLR1_ESM_LANE_0_EQUALIZATION_CNTL_20GT` through `BIFPLR1_ESM_LANE_15_EQUALIZATION_CNTL_20GT`, and `BIFPLR1_ESM_LANE_0_EQUALIZATION_CNTL_25GT` through `BIFPLR1_ESM_LANE_15_EQUALIZATION_CNTL_25GT`. Each lane register exposes downstream-port and upstream-port transmit preset fields in the low and high nibbles.
- It defines `BIFPLR1_PCIE_CCIX_TRANS_CAP` at the end of the `BIFPLR1` portion, with transaction-layer capability fields visible in this chunk.

Most of the range is the `addressBlock: nbio_pcie0_bifplr2_cfgdecp` block for `BIFPLR2`, which mirrors a PCI/PCIe bridge configuration space:

- Basic PCI bridge configuration and identity fields: vendor/device ID, command/status, revision/class/interface, cache line, latency, header, BIST, BARs, bus numbers, I/O and memory base/limit windows, prefetchable base/limit upper dwords, capability pointer, interrupt line/pin, external bridge control, vendor capability list, adapter/subsystem IDs, power-management capability and status/control.
- PCIe capability fields: PCIe capability list/header, device control/status, link capability/status, slot capability/control/status, root control/capability/status, device control/status 2, link status 2, slot capability/control/status 2, MSI and subsystem ID capability data, and MSI map capability fields.
- PCIe enhanced capabilities: vendor-specific enhanced capability, virtual-channel capability/control/status/resource fields for VC0 and VC1, device serial number, advanced error reporting status/mask/severity/capability/header-log/root-error/source-ID/TLP-prefix fields, secondary enhanced capability, lane error status, per-lane equalization control for lanes 0-15, ACS, multicast, LTR, ARI, and DPC/root-port PIO error handling fields.
- PCIe ESM capability fields: ESM capability list/header/status/control and capability bitmap registers `BIFPLR2_PCIE_ESM_CAP_1` through `BIFPLR2_PCIE_ESM_CAP_7`. These bitmaps enumerate supported ESM data-rate points from 8.0 GT through 28.0 GT in 0.1 GT increments, split across seven 32-bit capability registers.
- Data Link Feature and 16 GT PHY capability fields: DLF capability/status, 16 GT enhanced capability list, 16 GT link capability/status, parity mismatch status registers, and per-lane 16 GT equalization control for lanes 0-15.
- PCIe margining fields: margining enhanced capability list, port capability/status, and lane 0-15 margining control/status registers using the same receiver number, margin type, usage model, and payload layout as the `BIFPLR1` margining lane macros.
- `BIFPLR2` CCIX/ESM fields: CCIX capability list/header/capability/status/required/optional capability registers and the beginning of 20 GT ESM lane equalization controls.

The chunk ends after the complete `BIFPLR2_ESM_LANE_8_EQUALIZATION_CNTL_20GT` block; later 20 GT lane blocks are outside the requested range.

## Control Flow

There is no runtime control flow in this chunk. The macros are passive compile-time constants.

The intended consuming flow is indirect:

1. NBIO 7.7 driver code includes `nbio_7_7_0_offset.h` for register addresses and `nbio_7_7_0_sh_mask.h` for field shifts/masks.
2. Register helpers such as AMDGPU `REG_SET_FIELD`/`REG_GET_FIELD` style macros combine `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants with read-modify-write values.
3. The assembled values are written to NBIO/PCIe configuration registers or used to decode register reads.

Within this range, the constants describe PCIe bridge configuration, capability discovery, link/equalization state, error reporting, ESM data-rate capability, CCIX capability metadata, and per-lane margining/equalization fields. Any branch decisions based on these fields occur in external driver code, not in this header.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state fields that may be read or programmed elsewhere:

- PCI command/status and bridge window registers affect bus mastering, memory/I/O decoding, interrupt behavior, bridge routing windows, and error status reporting.
- PCIe device/link/slot/root fields describe or control payload size, read request size, link width/speed/status, slot events, root error reporting, and second-generation capability bits.
- AER, DPC, and RP PIO fields describe error status, masks, severity, logs, source IDs, and system-error signaling.
- VC, ACS, MC, LTR, ARI, DLF, ESM, CCIX, 16 GT PHY, margining, and equalization fields expose optional PCIe or vendor-specific capability state.
- Per-lane equalization/margining constants map repeated lane-specific hardware state. Their instance suffixes are part of the API because consumers may select lane macros by generated names.

Incorrect values in this header do not corrupt local C memory; they misdescribe hardware bit layouts. The practical failure mode is that consumers preserve, clear, set, or decode the wrong NBIO/PCIe register bits.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes both `nbio/nbio_7_7_0_offset.h` and `nbio/nbio_7_7_0_sh_mask.h`, making this header part of the NBIO 7.7 implementation's register API.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h` is the matching address header. This chunk only names bit positions and masks; it cannot identify absolute register addresses on its own.
- Common AMDGPU register helpers depend on the exact generated naming convention. Macro spelling is therefore an API contract, not just documentation.
- Similar macro families exist in other NBIO generations, including `nbio_7_2_0_sh_mask.h`, but the values here must be treated as ASIC-specific NBIO 7.7.0 data.
- The visible `BIFPLR1` and `BIFPLR2` blocks are paired with corresponding `cfgBIFPLR1_*` and `cfgBIFPLR2_*` offset macros in the offset header.

## Risks And Invariants

- Numeric fidelity is the key invariant. A one-bit shift or mask error can silently program an unrelated PCIe bridge or capability field.
- Macro names are stable API. Renaming a register or field macro can break token-pasting helpers or generated register access code even when the numeric value is unchanged.
- Repeated lane families must remain aligned. Margining control/status lanes 0-15, equalization lanes 0-15, and ESM lane presets must keep consistent lane suffixes and repeated field layouts.
- Repeated capability bitmap families must remain monotonic and correctly split across registers. The ESM data-rate bits progress through 0.1 GT increments across `BIFPLR2_PCIE_ESM_CAP_1` through `CAP_7`; copy/paste drift would compile but misadvertise link-rate capability.
- Some masks span whole registers, such as BAR/base/limit upper fields and reserved optional-capability fields. Consumers must not assume all masks are narrow feature bits.
- The chunk begins and ends mid generated file. Chunk-local completeness checks need to account for partial register families at both boundaries.
- This is generated hardware-description data. Manual edits risk diverging from the authoritative register database and from the paired offset header.

## Unresolved Cross-Chunk References

- Lines before 19747 contain the start of `BIFPLR1_LANE_13_MARGINING_LANE_STATUS`, including the receiver-number, margin-type, and usage-model status shift macros. This chunk starts at `LANE_13_MARGIN_PAYLOAD_STATUS__SHIFT` and the masks for the same register.
- Earlier lines also contain `BIFPLR1` PCIe bridge, ESM, 16 GT, and lane margining definitions for lanes before the visible lane 13/14/15 tail. Those are needed for a complete `BIFPLR1` map.
- Lines after 22188 continue the `BIFPLR2` 20 GT ESM lane equalization family with lanes 9-15, then continue into 25 GT equalization and later CCIX transaction-control definitions.
- The matching `cfgBIFPLR1_*` and `cfgBIFPLR2_*` offsets, base index macros, and address spaces are outside this chunk in `nbio_7_7_0_offset.h`.
- The actual runtime programming paths for PCIe bridge setup, link management, AER/DPC handling, margining, CCIX, and ESM are outside this chunk. This slice exposes the field metadata but not the policy for when fields are read or written.
