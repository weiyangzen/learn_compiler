# Chunk Research: chunk_3ac8e46aff00_0039

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 92933-95337

## Scope

This chunk is a middle slice of the generated NBIO 7.0 register shift/mask header. It contains C preprocessor constants for bitfield shifts and masks only; there are no functions, structs, enums, inline helpers, includes, or executable statements in the requested range.

The range starts inside the `BIFPLR2_2_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` register block, after that block's comment at line 92932, and continues through the end of the BIFPLR2_2 PCIe extended-capability field definitions. It then crosses an address-block marker at line 94060, `addressBlock: nbio_pcie0_bifplr3_cfgdecp`, and defines the beginning of the analogous BIFPLR3_2 PCI/PCIe configuration field map. The requested range ends one macro before the complete `BIFPLR3_2_PCIE_DPC_STATUS` field set; `RP_PIO_FIRST_ERROR_POINTER_MASK` is on line 95338 outside this chunk.

The visible data is generated-style, with register comments followed by paired `#define <REGISTER>__<FIELD>__SHIFT` and `#define <REGISTER>__<FIELD>_MASK` constants. This chunk contains 2,173 `#define` lines: 1,087 shift macros and 1,086 mask macros. The mismatch is caused by the line-range ending before the final visible `BIFPLR3_2_PCIE_DPC_STATUS` mask.

## APIs And Data Defined

- The public API surface is preprocessor constants consumed by AMDGPU/NBIO register access macros such as `REG_GET_FIELD`, `REG_SET_FIELD`, `WREG32_FIELD15`, and related SOC15 MMIO helpers.
- Macro names encode the register and bitfield, for example `BIFPLR2_2_PCIE_UNCORR_ERR_STATUS__DLP_ERR_STATUS__SHIFT` and `BIFPLR2_2_PCIE_UNCORR_ERR_STATUS__DLP_ERR_STATUS_MASK`.
- Shift constants are bit positions. Mask constants are the already-shifted bit masks, usually with an `L` suffix.
- The chunk covers two PCIe function/register-map prefixes:
  - `BIFPLR2_2`: 1,038 visible macros, mostly the tail of a PCIe configuration/extended-capability map.
  - `BIFPLR3_2`: 1,135 visible macros, starting at the `nbio_pcie0_bifplr3_cfgdecp` address block.
- The opening BIFPLR2_2 area covers Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, root error command/status, source IDs, and TLP prefix logs.
- The BIFPLR2_2 continuation defines PCIe secondary/link equalization, ACS, multicast, L1 PM substate, DPC, root-port PIO, and ESM fields.
- The BIFPLR2_2 ESM capability blocks are dense bitmaps for Equalization State Machine speeds: `PCIE_ESM_CAP_1` spans 8.0G through 10.9G, later blocks continue the pattern, and `PCIE_ESM_CAP_7` reaches 28.0G.
- The BIFPLR3_2 section begins with standard PCI/PCI bridge configuration fields: vendor/device IDs, command/status, revision/class codes, cache/latency/header/BIST, bus numbers, I/O and memory windows, interrupt line/pin, bridge controls, and capability pointers.
- Later BIFPLR3_2 fields cover PCI PM capability/status, PCIe capability/device/link/slot/root controls and status, second-generation capability fields, MSI and MSI-map capability fields, vendor-specific extended capability fields, virtual-channel resource fields, device serial number, AER, secondary/link equalization, ACS, multicast, L1 PM substate, and DPC fields.
- Many registers are represented as single full-width fields, such as header/TLP/PIO log words with mask `0xFFFFFFFFL`; others expose packed control/status bitfields.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow indirectly when included by driver code:

1. A consumer includes `nbio_7_0_sh_mask.h` with the matching NBIO offset/default/SMN headers.
2. Driver code reads a 32-bit register through a SOC15 or PCIE accessor.
3. `REG_GET_FIELD`-style helpers use `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` to extract a field value.
4. `REG_SET_FIELD` or `WREG32_FIELD15`-style helpers use the same constants to clear and insert a field before writing the register back.

The chunk therefore affects runtime behavior only through the correctness of generated bit positions. For example, a wrong AER mask would make error-status handling inspect or update the wrong bit, while a wrong PCI command/status field could change how bridge/device configuration is interpreted by consumers.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state layout for NBIO/PCIe registers.
- Consumers may use the fields to inspect or program PCIe error state, link status, equalization settings, ACS policy, multicast controls, L1 substate timing, DPC behavior, bridge windows, MSI information, virtual channels, and root-port PIO diagnostics.
- Status-like fields include PCIe AER correctable/uncorrectable status bits, root error status bits, lane error status bits, DPC trigger/busy fields, and PIO error-class bits.
- Control-like fields include error masks/severity, root error report enables, ACS enables, multicast enables, L1 PM substate enables/timers, DPC trigger/interrupt/software-trigger controls, PCI command bits, bridge control bits, link control fields, slot control fields, and virtual-channel controls.
- Capability-like fields describe what hardware advertises rather than a driver-owned state value, including AER, PCIe link/device/slot/root capabilities, ACS, multicast, L1 PM substate, DPC, MSI, virtual channel, and vendor-specific capability headers.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`; it supplies register addresses such as `reg...`/`mm...` names while this chunk supplies field layout.
- The matching default header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`; defaults for some visible registers, such as `smnBIFPLR2_2_PCIE_UNCORR_ERR_STATUS_DEFAULT` and `smnBIFPLR3_2_PCIE_DPC_STATUS_DEFAULT`, are outside this chunk.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c` includes this header and uses NBIO 7.0 masks/shifts through SOC15, PCIE, and field-update helpers.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c` also includes the NBIO 7.0 generated headers and uses PCIe/NBIO field helpers for SOC15-era devices.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h` includes this header as part of the SMU10 register bundle.
- The macros depend on common AMDGPU bitfield helper definitions, especially token-pasting helpers that expect exactly the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- Nearby NBIO generated variants such as `nbio_7_7_0_sh_mask.h` contain analogous BIFPLR2_2/BIFPLR3_2 fields, but this file is the NBIO 7.0 hardware contract and should not be mechanically substituted with another ASIC version.

## Risks And Invariants

- Exact generated values are the core invariant. A one-bit error in either a shift or mask can silently corrupt register interpretation or updates.
- Every complete field definition should have a matching shift and mask. This requested range is not complete at either boundary: the first register comment is just before the chunk, and the final `BIFPLR3_2_PCIE_DPC_STATUS__RP_PIO_FIRST_ERROR_POINTER_MASK` is just after it.
- Shift and mask values must agree. For single-bit fields, the mask should equal `1 << SHIFT`; for multi-bit fields, the mask width and position must match the hardware field.
- Token-pasted consumers require stable macro names. Renaming `BIFPLR3_2_PCIE_LANE_10_EQUALIZATION_CNTL` fields, changing underscore placement, or altering `_MASK`/`__SHIFT` suffixes can break compilation even if numeric values remain unchanged.
- Repeated blocks are intentional. Equalization controls for lanes 0-15, AER status/mask/severity blocks, root-port PIO status/mask/severity/syserror/exception blocks, and BIFPLR2_2/BIFPLR3_2 capability blocks share shapes; duplicate-looking masks are expected and are not by themselves evidence of copy-paste error.
- Some masks are 16-bit capability fields while others are 32-bit register fields. Width-sensitive consumers must not assume all masks cover a full 32-bit register.
- The BIFPLR3_2 bridge configuration block contains standard PCI fields whose semantics are constrained by the PCIe specification; generated values should match spec-defined bit positions.
- Manual edits are high risk because this header is likely generated from an ASIC register database. Regeneration and comparison against sibling offset/default headers are safer than hand-editing individual constants.

## Unresolved Cross-Chunk References

- Lines before 92933 contain the start of the current BIFPLR2_2 PCIe configuration map, including the comment for `BIFPLR2_2_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` and preceding device-serial-number fields.
- Line 95338 contains the missing mask for `BIFPLR3_2_PCIE_DPC_STATUS__RP_PIO_FIRST_ERROR_POINTER`; later lines continue into `BIFPLR3_2_PCIE_DPC_ERROR_SOURCE_ID` and root-port PIO status/mask fields.
- Register addresses for all visible fields are outside this chunk in `nbio_7_0_offset.h`; without them this range identifies field positions but not absolute MMIO/SMN locations.
- Hardware reset/default values are outside this chunk in `nbio_7_0_default.h`.
- Runtime use sites that decide when to read, write, mask, clear, or preserve these fields are outside this generated header, primarily in AMDGPU NBIO, SOC15, PCIe, SMU/power-management, and error-handling code.
- The generator or authoritative ASIC register database is not present in this range, so the reason for any reserved gaps, repeated field shapes, or BIFPLR2_2 versus BIFPLR3_2 differences remains external.
