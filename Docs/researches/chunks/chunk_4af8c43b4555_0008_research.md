# Chunk Research: chunk_4af8c43b4555_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 17241-19645

## Scope

This chunk is a middle slice of the generated NBIO 7.0 shift/mask header. It contains C preprocessor constants for bitfield positions and masks in PCIe bridge/root-port configuration registers. The range is data-only: no functions, structs, enums, inline helpers, or executable statements appear here.

The chunk starts inside the `BIFPLR1_0_SLOT_CAP` register definition, continues through the rest of many `BIFPLR1_0` PCIe capability and extended capability field definitions, switches at line 18724 to the `nbio_pcie0_bifplr2_cfgdecp` address block, and then defines the early/middle `BIFPLR2_0` field map through the first line of `BIFPLR2_0_PCIE_TLP_PREFIX_LOG0`.

Visible content is grouped by register comments such as `//BIFPLR1_0_SLOT_CNTL` and `//BIFPLR2_0_PCIE_UNCORR_ERR_STATUS`. The requested range contains 2,174 `#define` directives across 229 visible comment groups: 1,083 `__SHIFT` constants and 1,091 mask constants.

## APIs And Data Defined

- The public API surface is a large set of preprocessor macros named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros provide the least-significant bit position for a field, for example `BIFPLR1_0_SLOT_CNTL__HOTPLUG_INTR_EN__SHIFT 0x5` and `BIFPLR2_0_PCIE_ROOT_ERR_STATUS__ADV_ERR_INT_MSG_NUM__SHIFT 0x1b`.
- `_MASK` macros provide the bitmask for that field, for example `BIFPLR1_0_SLOT_CNTL__HOTPLUG_INTR_EN_MASK 0x0020L` and `BIFPLR2_0_PCIE_ROOT_ERR_STATUS__ADV_ERR_INT_MSG_NUM_MASK 0xF8000000L`.
- Unlike offset headers, this chunk does not define register addresses or base indexes. It must be paired with `nbio_7_0_offset.h` for register location and with MMIO/PCIe access helpers for reads and writes.

Major visible register families include:

- `BIFPLR1_0` PCIe slot/root/device/link capability registers: slot control/status, root control/status, second device/link/slot capability blocks, MSI capability and message data/address fields, SSID, MSI mapping, vendor-specific extended capability, virtual channel capability/control/status, VC0/VC1 resource controls, device serial number, advanced error reporting, secondary PCIe capability, lane equalization controls for lanes 0-15, ACS, multicast, L1 PM substates, DPC, RP PIO, and ESM capability blocks.
- `BIFPLR1_0` error and diagnostic fields: uncorrectable/correctable error status, masks, severity, advanced error capability/control, TLP header logs, root error command/status, source IDs, TLP prefix logs, DPC state, RP PIO masks/severity/system-error/exception routing, RP PIO header/prefix logs, and ESM status/control/capability data.
- `BIFPLR2_0` conventional PCI/PCIe bridge configuration fields: vendor/device IDs, command/status, revision/class/prog-interface, cache-line/latency/header/BIST, bus number and latency, I/O and memory base/limit windows, secondary status, prefetchable windows, capability pointer, interrupt line/pin, bridge controls, power-management capability/status/control, PCIe capability, device/link/slot/root capability/control/status, MSI, SSID, MSI mapping, vendor-specific extended capability, virtual channel capability/resource controls, device serial number, and advanced error reporting through `PCIE_TLP_PREFIX_LOG0`.

## Control Flow

There is no runtime control flow in this chunk. The macros influence compiled code through expansion in register helper macros.

The typical consuming flow is:

1. A NBIO 7.0 consumer includes `nbio_7_0_offset.h` and `nbio_7_0_sh_mask.h`.
2. Code reads a register using an address macro such as `mm...`, `cfg...`, or a SOC15/PCIe helper from the offset header.
3. A helper such as `REG_GET_FIELD`, `REG_SET_FIELD`, `WREG32_FIELD15`, or a hand-written mask/shift expression uses the field macros from this header.
4. The resulting value is written back to hardware or interpreted as PCIe/NBIO state.

The chunk therefore affects control flow indirectly. A wrong mask or shift can make a caller branch on the wrong PCIe status bit, program the wrong enable bit, clear the wrong error bit, or mis-route an interrupt/error handling path while still compiling cleanly.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data used to extract, set, clear, or test hardware register fields.
- Hardware state reached through consumers includes PCIe bridge command/status bits, link speed/width/training/equalization state, hotplug slot controls, PME/root status, MSI address/data controls, virtual channel arbitration and resource mapping, advanced error reporting masks/severities/status, DPC and RP PIO state, ACS policy bits, multicast controls, L1 power-management timing/control bits, and ESM capability/status/control fields.
- Many status fields are likely write-one-to-clear or hardware-owned in the PCIe configuration space, but this header only supplies field geometry. The access semantics must come from the PCIe/NBIO hardware specification and the caller.
- Several full-width log fields use `0xFFFFFFFFL` masks, including TLP header and prefix log registers. Consumers must treat those as data payload fields rather than individual control bits.

## Dependencies

- Direct local includes of this header appear in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- The matching address/default dependencies are `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h` and `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`.
- `nbio_v7_0.c` shows the common use pattern for this family of macros: read a NBIO/PCIe register, use `REG_SET_FIELD` or mask/shift constants from this header, then write the modified value back.
- `soc15.c` includes this header as part of broader SOC15 ASIC setup alongside other generated IP offset and mask headers.
- `smu10_inc.h` includes the same NBIO 7.0 generated headers for PowerPlay/SMU10 code that needs NBIO register definitions.
- Related generated comparison points exist in sibling NBIO revisions such as `nbio_7_2_0_sh_mask.h` and `nbio_7_7_0_sh_mask.h`, but this file is the NBIO 7.0 field contract.

## Risks And Invariants

- Numeric fidelity is the central invariant. Changing a mask or shift can silently corrupt PCIe/NBIO register programming while preserving compilation.
- Field names are part of a token-pasting API. Callers and helper macros rely on exact register and field spelling, including instance prefixes such as `BIFPLR1_0` versus `BIFPLR2_0`.
- Shift and mask pairs must remain consistent. A field's mask should cover the same bit range implied by its shift; mismatched pairs can make `REG_SET_FIELD`-style helpers lose data or overwrite adjacent bits.
- The two visible root-port blocks are similar but not interchangeable. Copying a `BIFPLR1_0` field macro into a `BIFPLR2_0` access, or vice versa, can compile if field names line up elsewhere but would describe the wrong register instance.
- Reserved fields appear throughout the range, often with broad masks such as `0xFFFFL` or `0xFFFFFFFFL`. Consumers should not infer that reserved bits are safe to write merely because masks are defined.
- PCIe error-status, root-error, DPC, and RP PIO masks are especially sensitive because clearing, masking, or changing severity on the wrong bit can hide hardware faults or generate incorrect system-error behavior.
- This range is not a standalone header slice. It starts and ends in the middle of register groups, so chunk-local validators will see incomplete groups at both boundaries.

## Unresolved Cross-Chunk References

- Lines immediately before this chunk contain the start of `BIFPLR1_0_SLOT_CAP`, including its comment header and early field definitions. This chunk starts at `BIFPLR1_0_SLOT_CAP__ELECTROMECH_INTERLOCK_PRESENT__SHIFT`.
- Lines immediately after this chunk contain `BIFPLR2_0_PCIE_TLP_PREFIX_LOG0__TLP_PREFIX_MASK`, the remaining `BIFPLR2_0` TLP prefix logs, secondary PCIe capability, link control 3, lane error/equalization controls, and later capability groups.
- The include guard, license, and earlier NBIO 7.0 field definitions are outside this range; this chunk cannot be parsed as a complete standalone header.
- Register offsets for the visible field groups are outside this file's field data and must be resolved through `nbio_7_0_offset.h`, for example `cfgBIFPLR1_0_SLOT_CNTL` and `cfgBIFPLR2_0_PCIE_UNCORR_ERR_STATUS`.
- Runtime meaning of write semantics, reset values, side effects, and PCIe capability chaining requires neighboring generated headers, the NBIO hardware specification, and consumer code in the AMDGPU NBIO/SOC15/SMU paths.
