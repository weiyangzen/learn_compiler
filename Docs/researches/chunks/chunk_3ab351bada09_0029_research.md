# Chunk Research: chunk_3ab351bada09_0029

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 68384-70796

## Scope

This chunk is a middle slice of the generated NBIO 7.7.0 shift/mask header. It is data-only C preprocessor content: no functions, structs, enums, executable statements, or include-guard boundaries are visible in this requested range.

The range starts inside the `BIFPLR1_0_ESM_LANE_5_EQUALIZATION_CNTL_25GT` field group, continues through the tail of the `BIFPLR1_0` PCIe equalization/CCIX/32GT link fields, then enters `addressBlock: nbio_pcie0_bifplr2_cfgdecp` at line 68488. Most of the chunk defines `BIFPLR2_0_*` PCI/PCIe configuration-space field shifts and masks. It ends inside `BIFPLR2_0_LANE_14_MARGINING_LANE_CNTL`, after only the first two shift macros for that register are visible.

## APIs And Data Defined

- The public surface is 2,169 `#define` constants for register bitfields, split into 1,085 `__SHIFT` constants and 1,084 `_MASK` constants. The one-count difference is due to chunk boundaries splitting field groups.
- Macro names follow the generated pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, for use with token-pasting register helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`.
- The `BIFPLR1_0` portion covers PCIe lane equalization at 25 GT/s for lanes 5-15, CCIX transaction capability/control fields, and 32 GT/s link capability/control/status fields.
- The `BIFPLR2_0` portion begins with conventional PCI bridge/header fields: vendor/device IDs, command/status, revision/class/prog interface, cache/latency/header/BIST, bus numbering, I/O and memory window limits, ROM base, interrupt line/pin, bridge control, and vendor/PM capability list fields.
- PCIe base capability macros cover device, link, slot, root, and PCIe 2.0 fields, including payload/read-request sizes, error reporting enables, link speed/width/status, retrain/disable/common-clock controls, slot power/attention/hot-plug fields, root error reporting, atomic/TPH/LTR/OBFF-related capability bits, and link speed target/status bits.
- MSI, SSID, MSI map, vendor-specific, virtual-channel, and device-serial-number capability fields are present.
- Advanced Error Reporting fields include uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, root error command/status/source IDs, and TLP prefix logs.
- Secondary PCIe extended capabilities cover link control 3, lane error status, per-lane equalization controls for lanes 0-15, ACS capability/control, multicast capability/control/address/receive/block/overlay BAR fields, L1 PM substate capability/control, DPC capability/control/status/error source, and root-port PIO status/mask/severity/system-error/exception/log fields.
- ESM fields are a major visible block: ESM capability list/header/status/control and `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7`, with dense per-speed capability bits from 8.0G through higher link-rate encodings.
- Later fields cover Data Link Feature capability/status, 16 GT/s PHY/link capability/control/status and parity mismatch registers, per-lane 16 GT/s equalization controls for lanes 0-15, and PCIe margining capability/status plus per-lane margining control/status for lanes 0-13 and the start of lane 14.

## Control Flow

There is no direct runtime control flow in this chunk. The generated constants participate in control flow only when C code includes this header and uses the masks/shifts to read, compose, or update NBIO/PCIe configuration registers.

The usual consuming flow is:

1. NBIO 7.7.0 code includes both `nbio_7_7_0_offset.h` and this `nbio_7_7_0_sh_mask.h` header.
2. A consumer selects a register offset macro such as `regBIFPLR2_0_PCIE_ESM_CAP_1` from the offset header.
3. Field helpers paste the register and field tokens to locate this chunk's `__SHIFT` and `_MASK` macros.
4. MMIO/config-space helpers read or write the register using `RREG32_*`, `WREG32_*`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, or SOC15 address helpers.

Incorrect masks or shifts can therefore change later hardware behavior by causing software to test the wrong bit, clear the wrong status flag, or write a field at the wrong bit position.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants define compile-time bit positions and masks for NBIO PCIe bridge/root-port state.
- State affected by consumers includes PCI command/status bits, bridge I/O and memory apertures, PCIe link training/equalization state, power-management capability and status fields, MSI routing fields, AER/DPC error reporting and logging, virtual-channel resources, ACS controls, multicast controls, L1 substate controls, data-link feature state, ESM capability reporting, 16 GT/s link state, and lane margining state.
- Many masks are single-bit flags, while others represent packed multi-bit fields such as link width/speed, payload size, bus numbers, capability IDs/versions/next pointers, error source IDs, and margining payloads.
- The `BIFPLR2_0` mask/shift macros must stay aligned with the matching `regBIFPLR2_0_*` offsets in `nbio_7_7_0_offset.h`; this header does not define register addresses by itself.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes this header with the matching `nbio_7_7_0_offset.h` for NBIO 7.7.0 register access.
- The paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; it supplies register offsets and base indexes such as the `regBIFPLR2_0_*` entries for ESM, DLF, 16 GT/s, and margining registers.
- Consumers depend on AMDGPU/SOC15 register helpers and field macros, including `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, `REG_SET_FIELD`, and related mask/shift token-pasting helpers.
- Closely related generated headers such as `nbio_7_0_sh_mask.h` and `nbio_7_2_0_sh_mask.h` contain similar `BIFPLR2_0` definitions, but this file is the ASIC-specific contract for NBIO 7.7.0.
- Hardware semantics come from the PCI/PCIe capability layout and AMD's NBIO register database; only the generated symbolic bit layout is visible here.

## Risks And Invariants

- Exact generated-register fidelity is the main invariant. A one-bit shift or mask error can silently corrupt PCIe capability reporting, link control, error handling, DPC behavior, or lane margining.
- Mask/shift pairs must remain paired by field name. Chunk-local validation must account for the split `BIFPLR1_0_ESM_LANE_5_EQUALIZATION_CNTL_25GT` group at the start and the split `BIFPLR2_0_LANE_14_MARGINING_LANE_CNTL` group at the end.
- Token spelling is part of the API. Renaming a register or field token can break `REG_SET_FIELD`/`REG_GET_FIELD` style macro expansion even if the numeric value is unchanged.
- Some address-level aliases are intentional in the matching offset header, especially for capability/status or lane groups packed into shared DWORDs. Duplicate offsets in the offset header should not automatically be treated as errors when these field masks occupy different bit positions.
- Per-lane blocks are repetitive and easy to miscopy. Lane number, field name, shift, and mask must remain synchronized across equalization and margining controls/status registers.
- Dense ESM capability masks use many adjacent single-bit speed encodings; off-by-one errors would advertise the wrong supported rate or training behavior.
- Multi-bit masks such as capability `NEXT_PTR`, link width/speed, error source IDs, DPC trigger/reason fields, and margining payloads must be used with their matching shifts before comparison or assignment.
- This generated header is not self-validating. Compile success only proves macro names exist; it does not prove the bit layout matches hardware.

## Unresolved Cross-Chunk References

- Lines before 68384 contain the beginning of `BIFPLR1_0_ESM_LANE_5_EQUALIZATION_CNTL_25GT`, including at least the missing DSP 25 GT/s preset shift macro.
- Lines after 70796 contain the rest of `BIFPLR2_0_LANE_14_MARGINING_LANE_CNTL`, the corresponding masks, subsequent lane 14 status and lane 15 margining definitions, later NBIO blocks, and the file's eventual closing guard.
- The matching `regBIFPLR1_0_*` and `regBIFPLR2_0_*` offset definitions are outside this file in `nbio_7_7_0_offset.h`.
- The actual code paths that program the specific `BIFPLR2_0` PCIe capability, AER/DPC, ESM, 16 GT/s, and margining registers are outside this chunk.
- The generator/source database that produced the NBIO 7.7.0 register map is not visible, so the authoritative reason for reserved fields, aliases, and repeated lane packing remains external.
