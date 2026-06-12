# Chunk Research: chunk_365a1ff63651_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 17308-19746

## Scope

This chunk is a middle slice of the generated NBIO 7.7.0 shift/mask header. It defines C preprocessor constants for bit positions and bit masks in PCIe bridge/configuration registers under the `BIFPLR0` and `BIFPLR1` prefixes.

The range is data-only header content: no functions, structs, enums, inline helpers, loops, branches, or mutable storage are declared here. The visible source starts in the middle of `BIFPLR0_LANE_6_MARGINING_LANE_CNTL`, completes the remaining visible `BIFPLR0` PCIe margining, CCIX, and ESM/equalization groups, then switches at `// addressBlock: nbio_pcie0_bifplr1_cfgdecp` into `BIFPLR1` PCI/PCIe configuration-space field definitions. It ends inside `BIFPLR1_LANE_13_MARGINING_LANE_STATUS`, before that register's masks and before lanes 14-15.

## APIs And Data Defined

The exported API is a large set of macros named:

- `BIFPLR0_<REGISTER>__<FIELD>__SHIFT`
- `BIFPLR0_<REGISTER>__<FIELD>_MASK`
- `BIFPLR1_<REGISTER>__<FIELD>__SHIFT`
- `BIFPLR1_<REGISTER>__<FIELD>_MASK`

These are field-level companions to offset macros in `nbio_7_7_0_offset.h`. They are intended for register helpers that extract, set, or test a field by combining a mask with the matching shift.

Major visible register groups:

- `BIFPLR0_LANE_*_MARGINING_LANE_CNTL/STATUS` for PCIe lane margining fields on lanes 6-15. Each lane uses the same field layout: receiver number at bits 0-2, margin type at bits 3-5, usage model at bit 6, and payload at bits 8-15.
- `BIFPLR0_PCIE_CCIX_*` capability/header/capability/status/control groups. These define CCIX/ESM metadata such as capability IDs, vendor IDs, capability length, ESM mode support, reach length, recalibration need, calibration time, request/optional capabilities, and ESM status.
- `BIFPLR0_ESM_LANE_*_EQUALIZATION_CNTL_20GT` and `_25GT` for lanes 0-15. Each lane has downstream/upstream TX preset fields using low and high nibbles.
- `BIFPLR0_PCIE_CCIX_TRANS_CAP`, exposing optimized TLP format support.
- `BIFPLR1_VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST, BAR, bus numbering, IO/memory/prefetchable window, interrupt, and bridge-control registers for a PCI bridge-like config block.
- `BIFPLR1` conventional capabilities including vendor capability, subsystem ID, power management, MSI, PCIe capability, device/link/slot/root controls and status, and PCIe 2.0 secondary controls.
- `BIFPLR1` enhanced capability headers and payloads for vendor-specific, virtual channel, serial number, AER, secondary PCIe, ACS, multicast, LTR, ARI, DPC, ESM, data-link feature, 16GT PHY, and margining blocks.
- Dense AER/DPC/RP-PIO error surfaces: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header and TLP-prefix logs, root error command/source ID, DPC capability/status/source ID, and RP-PIO status/mask/severity/system-error/exception plus logs.
- Dense `BIFPLR1_PCIE_ESM_CAP_1` through `CAP_7` rate support bitmaps, covering 8.0G through 28.0G in 0.1G steps across multiple 32-bit registers.
- `BIFPLR1_LANE_*_EQUALIZATION_CNTL_16GT` for lanes 0-15 and `BIFPLR1_LANE_*_MARGINING_LANE_CNTL/STATUS` for lanes 0-13 within this chunk.

## Control Flow

There is no runtime control flow in this chunk. All semantics are compile-time constants.

The consuming flow is indirect:

1. A C source, notably `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`, includes `nbio_7_7_0_offset.h` and this matching `nbio_7_7_0_sh_mask.h`.
2. AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, and `WREG32_PCIE_PORT` combine a register name, a field name, the register offset macro, and the `__SHIFT`/`_MASK` macro pair.
3. The helper performs read-modify-write or extraction on the 16-bit/32-bit register value.

The chunk can therefore affect runtime behavior only through constants used by later register access code. If a field mask or shift is wrong, a consumer can set the wrong PCIe configuration bit, report the wrong error status, or misinterpret capability data.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants describe hardware state in NBIO PCIe bridge/configuration registers.
- State affected by consumers includes PCI command/status bits, bridge IO/memory window setup, power-management state, MSI capability state, device/link/slot/root PCIe controls, VC resource controls, AER status/masking/severity, DPC/RP-PIO diagnostics, ESM data-rate capabilities and enablement, data-link-feature exchange state, 16GT equalization fields, and PCIe margining command/status fields.
- Many fields are status or log fields, not ordinary writable controls. Consumers must respect PCIe write-1-to-clear or read-only semantics where applicable; this header does not encode access type.
- The repeated lane fields imply state is per-lane and per-port prefix. `BIFPLR0` and `BIFPLR1` macros with the same suffix are not interchangeable because they refer to different address blocks/register offsets even when the bit layout matches.

## Dependencies

- Direct include consumer visible in this repository: `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`.
- Matching register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; this chunk supplies only field positions and masks, not register addresses.
- The macros rely on AMDGPU's field helper convention where `REG_SET_FIELD(value, REGISTER, FIELD, new_value)` token-pastes `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
- SOC15/NBIO register access helpers supply the actual MMIO/indexed-register read and write behavior.
- Closely related generated headers such as `nbio_7_2_0_sh_mask.h` contain comparable PCIe/CCIX/ESM field layouts, but this file is the NBIO 7.7.0 ASIC contract.

## Risks And Invariants

- Exact macro names are part of the API. Token-pasting consumers will fail to compile if a prefix, register name, field name, or `__SHIFT`/`_MASK` suffix changes.
- Mask/shift pairs must remain numerically consistent. For example, the lane margining layout uses masks `0x0007`, `0x0038`, `0x0040`, and `0xFF00` with shifts 0, 3, 6, and 8; changing one side silently corrupts field access.
- Repeated lane and capability blocks are easy to damage with copy/paste edits. A lane number embedded in the macro name must match the lane number embedded in the field name.
- Some fields are narrow 16-bit config-space style fields and others are full 32-bit enhanced capability fields. Consumers must not assume every mask is 32-bit-wide or every register has the same access path.
- AER and DPC status/mask/severity registers intentionally reuse very similar field names with different semantic roles. Tools that group only by suffix may confuse status bits with mask bits or severity bits.
- The visible chunk starts and ends on partial register groups. Local completeness checks must not treat the first visible `BIFPLR0_LANE_6_MARGINING_LANE_CNTL__LANE_6_MARGIN_PAYLOAD_MASK` or the final `BIFPLR1_LANE_13_MARGINING_LANE_STATUS` shift macros as standalone errors without considering adjacent chunks.
- This generated header does not document reset values, access permissions, write-clear behavior, or side effects. Those properties must come from hardware specs or driver code.

## Unresolved Cross-Chunk References

- Lines before 17308 contain the start of `BIFPLR0_LANE_6_MARGINING_LANE_CNTL` and earlier `BIFPLR0` config and margining definitions.
- Lines after 19746 contain the rest of `BIFPLR1_LANE_13_MARGINING_LANE_STATUS`, `BIFPLR1` margining lanes 14-15, and later NBIO register field groups.
- The offset definitions needed to map these masks to concrete register addresses are outside this chunk in `nbio_7_7_0_offset.h`.
- The actual driver code paths that program or read most of these PCIe config fields are outside this header; this slice only shows the compile-time field catalog.
- The generator/source database for the ASIC register map is not visible, so this chunk cannot validate whether gaps, reserved bits, capability order, and access types match the underlying hardware specification.
