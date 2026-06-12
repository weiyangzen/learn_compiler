# Chunk Research: chunk_5049386e7de0_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 29364-31802

## Scope

This chunk is a middle slice of the generated AMD NBIO 7.2.0 shift/mask header. It contains C preprocessor register-field constants for NBIO/PCIe bitfields, not executable C code.

The range starts inside the `BIFPLR5_PCIE_ESM_CAP_7` register field group, continues through the tail of the `BIFPLR5` PCIe extended capability field definitions, then enters the `nbio_pcie0_bifplr6_cfgdecp` address block at line 30081. The `BIFPLR6` portion covers PCI configuration, bridge, PCIe capability, MSI, vendor-specific capability, virtual channel, AER, secondary PCIe, ACS, multicast, L1 PM substate, DPC/RP PIO, and early ESM capability field definitions. The range ends inside `BIFPLR6_PCIE_ESM_CAP_5`, before its remaining shifts and masks.

## APIs And Data Defined

- The public surface is a set of `#define` constants named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- This chunk contains 2,166 visible `#define` lines: 1,088 `__SHIFT` constants and 1,078 `_MASK` constants. The mismatch is expected because both ends of the requested range split register-field groups.
- The macros encode bit positions and bit masks for hardware register fields. Consumers use the shift to position field values and the mask to isolate/update fields in MMIO register values.
- The first visible group, `BIFPLR5_PCIE_ESM_CAP_7`, maps ESM advertised data-rate bits from `ESM_26P6G` through `ESM_28P0G` shifts plus masks for `ESM_25P0G` through `ESM_28P0G`; the beginning of that register group is in the previous chunk.
- The `BIFPLR5` tail includes:
  - Data Link Feature capability/status fields and 16 GT PHY capability/list/status/equalization fields.
  - Per-lane 16 GT equalization controls for lanes 0-15, each with downstream/upstream transmit preset fields.
  - PCIe margining capability, port status, and per-lane margining control/status fields for lanes 0-15.
  - CCIX capability/header, required/optional ESM capability, ESM status/control, per-lane 20 GT and 25 GT ESM equalization controls, and CCIX optimized TLP format support/enable fields.
- The `BIFPLR6` block starts with conventional PCI configuration-space fields such as vendor/device IDs, command/status bits, class/revision/header/BIST fields, bus and I/O/memory window fields, bridge control, capability pointers, and interrupt fields.
- The `BIFPLR6` PCIe capability area defines bitfields for power management, PCIe device/link/slot/root capability and control/status registers, Device Capabilities 2/Control 2, Link Capabilities 2/Control 2/Status 2, MSI, SSID, MSI map, vendor-specific extended capability, virtual channel resources, device serial number, and Advanced Error Reporting.
- Later `BIFPLR6` extended capability field groups cover secondary PCIe controls and per-lane equalization, ACS, multicast, L1 PM substates, DPC, Root Port PIO status/mask/severity/system-error/exception fields, and ESM capability/status/control fields.

## Control Flow

There is no runtime control flow in this chunk. It contains only macro definitions.

The indirect consuming flow is:

1. AMDGPU NBIO/PCIe code includes this generated `*_sh_mask.h` header together with matching register-offset headers.
2. Register helper macros use token-pasted names to locate a field's `__SHIFT` and `_MASK` constants.
3. Callers read a register value, mask and shift a field, or build a new field value before writing an MMIO register.
4. Hardware behavior changes according to the touched register, such as PCIe link training/equalization, margining, AER/DPC reporting, MSI capability programming, bridge windows, power management, ACS, multicast, CCIX, or ESM support signaling.

Because the chunk is declarative, all branch decisions, ordering constraints, polling, locking, and actual MMIO side effects are outside this range.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data used by consumers to interpret or update hardware register state.
- A correct `MASK`/`SHIFT` pair determines which bits of a 16-bit, 32-bit, or wider logical register field are read or modified.
- The affected hardware state includes PCI command/status enables, bridge bus/window setup, interrupt routing, power management state, PCIe link capability/control/status, slot/root controls, MSI/MSI-map fields, virtual channel resources, AER error status/mask/severity, DPC and RP PIO diagnostics, per-lane equalization controls, margining controls/status, CCIX ESM controls, and ESM data-rate capability bitmaps.
- The generated macro names are part of the ABI between this header and AMDGPU register helper macros; the field constants are not useful independently of the matching register offsets and MMIO access code.

## Dependencies

- This header depends on the generated NBIO 7.2.0 register naming scheme: `BIFPLR5_*` and `BIFPLR6_*` prefixes identify register instances/blocks, and the suffixes identify fields.
- Consumers need the matching NBIO 7.2.0 offset/header definitions that provide register addresses for the same register names. This file supplies only bit positions and masks.
- The macros are intended for AMDGPU/NBIO register access helpers that combine register offsets, masks, and shifts for read/modify/write operations.
- PCIe semantics come from standard PCI/PCIe capability layouts for command/status, bridge configuration, PM, MSI, PCIe capability, VC, AER, ACS, L1 PM substates, DPC, and secondary PCIe capability fields, plus AMD/vendor-specific CCIX/ESM fields.
- The `BIFPLR6` section is introduced by the visible generated comment `addressBlock: nbio_pcie0_bifplr6_cfgdecp`; the surrounding file defines neighboring address blocks and continuation groups outside this chunk.

## Risks And Invariants

- Generated register-map fidelity is the key invariant. A one-bit error in a mask or shift can make consumers read the wrong status bit or write the wrong control bit.
- Shift and mask constants must stay paired by exact macro spelling. Token-pasting consumers generally fail at compile time if names change, but numeric corruption can compile and fail only on hardware.
- Multi-bit masks such as command/status fields, capability version/next-pointer fields, error vectors, and ESM data-rate maps must preserve both width and position.
- Many per-lane groups are intentionally repetitive across lanes 0-15. Copy/paste or generator errors can silently swap lane numbers while retaining plausible masks.
- Some fields use full-register or reserved masks. Tools should not infer that a reserved/full-width mask is dead code; it can still be part of the generated contract.
- The requested line range is not a standalone syntactic unit. It starts after earlier `BIFPLR5_PCIE_ESM_CAP_7` shifts and ends before `BIFPLR6_PCIE_ESM_CAP_5` masks, so local pair-count validation will report false mismatches unless adjacent chunks are included.
- Because these definitions are hardware-facing, safe validation requires comparing against the ASIC register database or exercising the relevant AMDGPU paths on matching hardware; ordinary unit tests are unlikely to cover all bitfields.

## Unresolved Cross-Chunk References

- The start of `BIFPLR5_PCIE_ESM_CAP_7` is before line 29364; this chunk does not show shifts for `ESM_25P0G` through `ESM_26P5G`.
- `BIFPLR5` register groups before this range define earlier ESM capability registers and the broader PLR5 register context.
- `BIFPLR6_PCIE_ESM_CAP_5` continues after line 31802 with additional shifts and the corresponding masks; this chunk stops at `ESM_21P5G__SHIFT`.
- Later chunks likely contain the remainder of `BIFPLR6` ESM capability fields, subsequent address blocks, and the file's closing preprocessor structure.
- The matching offset definitions, base-address tables, MMIO helper implementations, and actual AMDGPU call sites are outside this chunk, so absolute addresses and runtime access order cannot be resolved here.
- The generator/source register database for `nbio_7_2_0_sh_mask.h` is not visible in this range, leaving the authoritative reason for field widths, reserved bits, and repeated per-lane layouts external.
