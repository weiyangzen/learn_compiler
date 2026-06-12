# Chunk Research: chunk_aa4848a81d58_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`
Line range: 4660-8789

## Scope

This chunk is a middle slice of an AMDGPU BIF 5.1 register field mask/shift header. It contains preprocessor constants only: 4,130 `#define` lines covering 2,065 field masks and 2,065 matching field shifts across 426 visible register names. There are no functions, declarations with storage, structs, enums, or executable statements in this line range.

The requested range starts inside the `BIF_RESET_EN` field list and ends inside the `D2F3_PCIE_ERR_CNTL`/`D2F3_PCIE_RX_CNTL` transition, so it is not a self-contained register block. It mainly defines field access metadata for BIF reset/control registers and repeated PCIe port/function register groups for `D2F1`, `D2F2`, and the beginning of `D2F3`.

## APIs And Exports

- The public surface is the macro namespace exported by including this header. Each field is represented by a pair:
  - `<REGISTER>__<FIELD>_MASK`
  - `<REGISTER>__<FIELD>__SHIFT`
- The macros are intended for register bitfield extraction, insertion, and read-modify-write helpers elsewhere in the AMDGPU driver. The chunk itself does not provide helper functions.
- General BIF/control register fields visible at the top include `BIF_RESET_EN`, `BIF_PIF_TXCLK_SWITCH_TIMER`, `BIF_BACO_MSIC`, `BIF_RESET_CNTL`, `BIF_RFE_CNTL_MISC`, `BIF_MEM_PG_CNTL`, plus indirect PCIe access registers `C_PCIE_P_INDEX` and `C_PCIE_P_DATA`.
- The bulk of the chunk exports PCIe bridge/port masks for:
  - Full `D2F1` register field coverage visible from port index/data through PCIe multicast overlay BAR fields.
  - Full `D2F2` register field coverage over the same broad groups as `D2F1`.
  - Partial `D2F3` coverage from port index/data through the start of receive/error-control fields at the chunk end.

## Register Groups Covered

- BIF reset and clock-control fields: reset enables/delays, PIF reset strap validity, FLR enable bits for functions 0-2, PLL acknowledgement/switch timers, BACO-related mux/reset selection, reset strap/link-training status, RFE access-mode fields, and BIF memory shutdown/timer fields.
- PCIe indexed access registers: `*_PCIE_PORT_INDEX`, `*_PCIE_PORT_DATA`, reserved/scratch/debug registers, and generic hardware debug bit fields.
- PCIe transaction-layer and flow-control fields: TX control, requester ID, outstanding non-posted request limits, transmit sequence/replay/ACK latency, advertised and initialized posted/non-posted/completion credits, credit error/status bits, FCU thresholds, and lane-status fields.
- PCIe error and RX policy fields: error reporting disable, generated LCRC/ECRC error injection, AER header log timeout/status, slave-buffer halt/reset status, RX ignore controls for IO/BE/message/CRC/config/completion/EP/length/payload/TC/UR/AT/PASID/prefix errors, TPH disable, and FLR timeout disable.
- Link-control and training fields: `PCIE_LC_CNTL*`, bandwidth-change controls, training controls, link-width controls, FTS controls, speed controls, CDR test controls, lane disable/corruption fields, coefficient forcing, best equalization settings, previous/current LC state history, and strap fields.
- PCI configuration-space fields: vendor/device/class/header/BIST, command/status bits, bridge bus/range/window fields, IRQ/bridge control, capability pointers, PM capability/status, PCIe capability/device/link/slot/root registers, MSI and subsystem ID capability fields, MSI mapping, vendor-specific capability fields, virtual-channel resources, serial number, AER uncorrectable/correctable status/mask/severity, header logs, root error reporting, secondary PCIe capability fields, lane equalization controls for lanes 0-15, ACS controls, and multicast capability/address/filter registers.

## Control Flow

There is no runtime control flow in this chunk. Compile-time behavior is limited to macro substitution by the C preprocessor.

Runtime control flow in consumers is inferred from the macro shapes:

- Driver code includes this header together with matching register offset headers and uses the `*_MASK`/`*__SHIFT` pairs when reading or writing MMIO/PCI configuration registers.
- Typical consumers compute field values by masking then shifting right, or by shifting a value left and applying the mask before register writes.
- Repeated `D2F1`, `D2F2`, and `D2F3` namespaces imply code may select a function-specific register block and use otherwise identical field names for each function.

No branch, loop, function call, locking, interrupt handling, or error path is implemented directly in the requested lines.

## State And Data Effects

- The chunk defines no mutable state and performs no I/O.
- It affects compiled code only through constants in expressions. Incorrect constants would change bit extraction or bit programming in downstream AMDGPU BIF/PCIe code.
- Field semantics indicate downstream state may include reset behavior, BACO/ACPI muxing, link training, PCIe power management, error reporting, MSI routing, virtual-channel negotiation, lane equalization, ACS, and multicast configuration.
- Because masks and shifts are separate macros, downstream correctness depends on each pair describing the same bit range. In this chunk the pair count is balanced: 2,065 masks and 2,065 shifts.

## Dependencies

- This file depends on consumers including it in a C/C++ preprocessor context; it has no local includes in this range.
- The names must align with register offset/address definitions from sibling AMDGPU ASIC register headers, likely the corresponding `bif_5_1_d.h` or related BIF 5.1 register definition files.
- Consumers commonly depend on AMDGPU register helper macros such as field get/set or `REG_SET_FIELD`-style APIs, but those helpers are outside this chunk.
- The numeric values are hardware contract data for AMD BIF 5.1. Their source of truth is likely generated from ASIC register specifications rather than maintained by handwritten logic.

## Risks And Invariants

- Boundary risk: line 4660 starts after earlier `BIF_RESET_EN` fields, and line 8789 stops before the `D2F3_PCIE_RX_CNTL` field list completes. Any merge or review must combine adjacent chunks for complete register groups.
- Positional or spelling changes are risky because external driver code may reference exact macro names. Renaming a field macro is an API break for all include users.
- Mask/shift consistency is the primary invariant. A mask with the wrong shift, or a shift that does not match its mask, silently corrupts hardware register programming.
- Repeated blocks for `D2F1` and `D2F2` are structurally near-identical. Copy/paste or generation drift between function namespaces would be difficult to detect from compilation alone if the names still exist.
- Reserved fields are still exported for several PCIe capability/status registers. Consumers should not treat reserved masks as safe-to-write bits unless the hardware programming guide explicitly allows it.
- Several fields control resets, FLR, link retraining, link width/speed changes, error injection, AER reporting, ACS, MSI, and multicast behavior. Misuse by consumers could cause device resets, link instability, lost interrupts, or incorrect PCIe error handling.
- Since this is a generated hardware header, manual edits should be avoided unless regenerated and validated against the authoritative register database.

## Unresolved Cross-Chunk References

- The beginning of `BIF_RESET_EN` is in the previous chunk; this range only contains the later fields from `BIF_COR_RESET_EN` onward.
- The remainder of the `D2F3` block, starting with `D2F3_PCIE_RX_CNTL` fields after `RX_IGNORE_BE_ERR`, continues in the next chunk.
- Any include guards, file-level comments, generation metadata, and earlier global register families are outside this range.
- Matching register address/offset macros are outside this file range and must be consulted to map these field definitions to actual MMIO or PCI configuration addresses.
- Actual AMDGPU call sites that read/write these fields are outside this header; this chunk alone cannot identify which fields are actively used by the driver.
- Validation tests or generated-header provenance are not visible in the requested lines.
