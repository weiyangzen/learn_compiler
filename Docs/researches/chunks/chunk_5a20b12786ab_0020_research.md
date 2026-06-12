# Chunk Research: chunk_5a20b12786ab_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 46374-48800

## Scope

This chunk is a generated AMD NBIO 2.3 bitfield shift/mask header segment for PCI configuration space registers under `BIF_CFG_DEV0_EPF0` virtual functions. It contains preprocessor definitions only; there are no functions, structs, enums, executable statements, or local algorithms.

The range starts inside the `VF25` register block at `BIF_CFG_DEV0_EPF0_VF25_LINK_CAP2`, includes the tail of `VF25`, then contains complete-looking generated blocks for `VF26` and `VF27`, and ends in the `VF28` block at `BIF_CFG_DEV0_EPF0_VF28_PCIE_ATS_CNTL`. The next visible line after the range begins `VF28` ARI definitions, so `VF28` is not complete in this chunk.

Visible address blocks and boundaries:

- `VF25` tail: no local `addressBlock` comment in-range; begins at `BIF_CFG_DEV0_EPF0_VF25_LINK_CAP2` and runs through `BIF_CFG_DEV0_EPF0_VF25_PCIE_ARI_CNTL`.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf26_bifcfgdecp`: complete repeated virtual-function config block from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf27_bifcfgdecp`: complete repeated virtual-function config block from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf28_bifcfgdecp`: starts at `VENDOR_ID` and continues through `PCIE_ATS_CNTL`; `PCIE_ARI_*` definitions continue after the requested line range.

## APIs And Data Defined

- Public API surface is generated C macro constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,142 visible `#define` lines. They define numeric bit positions and masks; no register offsets are defined here.
- `VF25` coverage includes PCIe link capability/control/status 2 fields, MSI and MSI-X capability fields, vendor-specific enhanced capability fields, PCIe Advanced Error Reporting fields, header/TLP prefix log fields, ATS fields, and ARI fields.
- `VF26` and `VF27` each define the same repeated PCI config layout:
  - Standard PCI header fields: vendor/device IDs, command/status, revision/class codes, cache line, latency, header type, BIST, BARs, CardBus CIS pointer, adapter/subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
  - PCIe capability fields: capability list header, PCIe capability metadata, device/link capabilities, controls, statuses, and PCIe 2.0 capability/control/status registers.
  - MSI and MSI-X fields: capability list pointers, enable bits, multi-message capability/enable, 64-bit support, per-vector masking capability, message address/data, masks, pending bits, MSI-X table/PBA BIR and offsets, function mask, and enable.
  - Vendor-specific enhanced capability fields: enhanced capability header, vendor-specific header, and two full-width scratch registers.
  - Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, TLP header logs, and TLP prefix logs.
  - ATS and ARI fields: enhanced capability headers, ATS invalidation/page/global support, STU and ATC enable, ARI function group capabilities/enables, and next-function/function-group fields.
- `VF28` repeats the same layout through ATS. Its visible part includes standard PCI header, PCIe capability, MSI/MSI-X, vendor-specific, AER, TLP log, TLP prefix log, and ATS definitions, but its ARI definitions are outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants consumed by AMDGPU/NBIO register access code and generated register helper layers.

The implied usage flow is:

1. A driver source includes this shift/mask header with the matching NBIO offset header.
2. Register access helpers select a register by symbolic name and use token-pasted `__SHIFT` and `_MASK` constants to encode or decode fields.
3. Read/modify/write helpers clear the masked bits, shift a caller-provided value by the field shift, and write the resulting value to PCI configuration/MMIO-backed hardware registers.
4. Hardware observes configuration changes for SR-IOV virtual functions, PCIe link state, interrupt capabilities, AER reporting, ATS translation behavior, or ARI function routing.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- Consumers can use these definitions to mutate PCI command bits such as I/O access, memory access, bus mastering, parity/SERR behavior, and interrupt disable for `VF26`, `VF27`, and `VF28`.
- PCIe control fields expose stateful hardware behavior: max payload/read request size, relaxed ordering, no-snoop, extended tags, phantom functions, aux power, corrected/nonfatal/fatal/unsupported error reporting, link retraining, common clock configuration, extended sync, hardware autonomous width/speed disable, target link speed, compliance mode, and de-emphasis controls.
- MSI/MSI-X definitions map interrupt delivery state: MSI enable and vector count, 64-bit address/data fields, masks and pending bits, MSI-X enable/function mask, table location, and pending-bit-array location.
- AER definitions expose hardware error state and policy. Status fields report errors; mask fields suppress reporting; severity fields classify uncorrectable errors; capability/control fields expose ECRC generation/checking, multi-header recording, TLP prefix log presence, and completion-timeout logging.
- ATS/ARI fields control or report PCIe enhanced capability state: ATS invalidate queue depth, page-aligned request support, global invalidate support, ATC enable, STU value, ARI multifunction/ACS function group capabilities, next function number, and ARI function group selection.
- Full-width fields such as BARs, scratch registers, header logs, TLP prefix logs, MSI masks, MSI pending bits, and message high address use `0xFFFFFFFFL` masks and are intended to expose entire 32-bit register payloads.

## Dependencies

- The matching register address definitions are expected in the corresponding NBIO 2.3 offset header, likely `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`; this chunk only supplies field layout.
- Consumers depend on AMD register helper macros that combine offsets, shifts, and masks, commonly via generated `REG_GET`, `REG_SET`, `REG_UPDATE`, or equivalent NBIO/AMDGPU accessors.
- The semantic register model depends on PCI/PCIe capability layouts: base PCI config header, PCIe capability structure, MSI, MSI-X, vendor-specific enhanced capability, AER, ATS, and ARI.
- The SR-IOV virtual-function numbering is encoded in macro names (`VF25` through `VF28`). Call sites or generated tables must select the matching VF instance; the macro layer does not enforce consistency.
- Correctness depends on the external ASIC register database that generated this file. This chunk does not include reset values, access permissions, write-one-to-clear behavior, or side-effect annotations beyond field names.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask compiles cleanly but can read or write the wrong hardware bit.
- Shift/mask pairs must stay synchronized: every `<REGISTER>__<FIELD>__SHIFT` should correspond to the same `<REGISTER>__<FIELD>_MASK` with compatible bit width.
- Repeated VF blocks should preserve identical layouts where hardware repeats the same virtual-function config space. `VF26`, `VF27`, and visible `VF28` definitions appear structurally repeated; generator drift would be difficult to catch by compilation alone.
- The chunk starts at a mid-block boundary. `VF25` standard header, first-generation PCIe capability, and device capability/control/status definitions are in the previous chunk, so a per-file merger must avoid treating this range as a complete `VF25` block.
- The chunk ends at another mid-block boundary. `VF28_PCIE_ARI_ENH_CAP_LIST`, `VF28_PCIE_ARI_CAP`, and `VF28_PCIE_ARI_CNTL` begin after line 48800, so this range cannot validate full `VF28` completeness.
- Status, mask, severity, and clear/control fields are adjacent and similarly named in AER blocks. Consumers must not confuse status bits with mask or severity bits.
- MSI/MSI-X table and PBA fields split BIR and offset into low-bit and upper-bit masks. Incorrect use can point interrupt tables at the wrong BAR or offset.
- PCIe link control/status fields mix writable controls with read-only status-style fields. The header does not encode access type, so misuse is only prevented by higher-level driver knowledge.
- Several fields have reserved or vendor-specific naming, such as `DRS_SUPPORTEDRESERVED`, `RESERVED`, and vendor scratch registers. Call sites should treat these as hardware-contract values rather than self-documenting behavior.

## Unresolved Cross-Chunk References

- The beginning of `VF25` is outside this range. Earlier chunks are needed for `VF25` standard PCI header, original PCIe capability, device capability/control/status, and `DEVICE_CAP2/CNTL2/STATUS2` definitions immediately preceding `LINK_CAP2`.
- The rest of `VF28` is outside this range. The next chunk is needed for `VF28_PCIE_ARI_ENH_CAP_LIST`, `VF28_PCIE_ARI_CAP`, and `VF28_PCIE_ARI_CNTL`.
- Later virtual functions beginning with `VF29` are outside this range and are needed to verify continued repeated block generation.
- Register offsets, base address blocks, access methods, and actual call sites that consume these masks are not present in this shift/mask chunk.
- Hardware reset values, read/write permissions, write-one-to-clear semantics, and SR-IOV policy decisions must be resolved from generated register metadata or driver code outside this source range.
