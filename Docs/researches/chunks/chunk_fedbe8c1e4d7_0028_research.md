# Chunk Research: chunk_fedbe8c1e4d7_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 66006-68487

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header slice. It contains C preprocessor definitions only: no functions, structs, enums, executable statements, or include directives appear in the requested range.

The slice starts at the final mask macro for `BIF_CFG_DEV1_EPF1_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, then covers the remainder of the visible `BIF_CFG_DEV1_EPF1_0` PCIe extended-capability field definitions through its TPH steering table. At line 66771 it enters `addressBlock: nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp` and defines the beginning of the `BIF_CFG_DEV2_EPF0_0` PCI config-space and PCIe capability field map through `BIF_CFG_DEV2_EPF0_0_MARGINING_PORT_STATUS`. The chunk ends immediately before the per-lane PCIe margining control/status register groups.

## APIs And Data Defined

- The public API surface is 2,109 `#define` constants named in the generated form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `__SHIFT` constants define the bit offset of a hardware register field.
- `_MASK` constants define the already-positioned bit mask for the same field. Most masks are 32-bit constants with an `L` suffix; several PCI config fields use 16-bit-looking masks such as `0x00FFL`, `0xFF00L`, or `0x0001L`.
- The macros are meant to pair with address macros in `nbio_7_2_0_offset.h`, for example `regBIF_CFG_DEV1_EPF1_0_PCIE_UNCORR_ERR_STATUS` and `regBIF_CFG_DEV2_EPF0_0_PCIE_TPH_REQR_CAP`.

Major visible register groups:

- `BIF_CFG_DEV1_EPF1_0_PCIE_*`: advanced error reporting status/mask/severity, correctable error status/mask, AER control, header logs, TLP prefix logs, resizable BAR capability/control for BAR1-BAR6, power budget, dynamic power allocation, ACS, PASID, ARI, TPH requester capability/control, and TPH steering table entries 0-63.
- `BIF_CFG_DEV2_EPF0_0_*`: PCI configuration header fields such as vendor/device ID, command/status, class/revision, cache/latency/header/BIST, BARs, ROM BAR, capability pointer, interrupt line/pin, subsystem adapter ID, power management, USB-related `SBRN`/`FLADJ`/`DBESL_DBESLD`, PCIe capability, device/link capability/control/status, MSI and MSI-X, vendor-specific capability, virtual channels, AER, BAR, power budget, DPA, secondary PCIe capability, per-lane equalization, ACS, PASID, LTR, ARI, TPH, DLF, 16GT PHY/link/equalization, and margining port capability/status.
- Repeated tables are prominent: both visible device/function blocks expose `PCIE_TPH_ST_TABLE_0` through `PCIE_TPH_ST_TABLE_63`, each with lower and upper 8-bit steering-tag entries.
- Repeated lane groups are visible for `BIF_CFG_DEV2_EPF0_0_PCIE_LANE_0_EQUALIZATION_CNTL` through lane 15 and `BIF_CFG_DEV2_EPF0_0_LANE_0_EQUALIZATION_CNTL_16GT` through lane 15, with downstream/upstream preset fields.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by driver code and helper macros during MMIO or PCIe-port register access.

The usual consuming flow is:

1. NBIO code includes `nbio_7_2_0_offset.h` for register addresses and `nbio_7_2_0_sh_mask.h` for field positions.
2. A caller reads or constructs a register value using `RREG32_*`, `WREG32_*`, or PCIe-port helpers around `SOC15_REG_OFFSET(...)`.
3. Field helper macros such as `REG_SET_FIELD` or related AMDGPU bitfield helpers paste the register and field names to locate `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
4. The transformed value is written back to hardware, or read fields are interpreted as capability/status data.

This chunk therefore affects control flow indirectly. A wrong shift or mask can make later code test the wrong status bit, fail to clear or mask a PCIe error, advertise the wrong capability, or program the wrong lane/link/power-management field.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumer-visible state is hardware register state in NBIO PCIe configuration and capability space.
- Error-related fields cover AER uncorrectable and correctable status, mask, and severity bits such as DLP, surprise down, poisoned TLP, flow-control, completion timeout/abort, malformed TLP, ECRC, unsupported request, ACS violation, internal error, blocked TLP, and TLP-prefix errors.
- Link and capability state includes PCIe command/status, device and link capabilities, control/status registers, link speed/width, ASPM/L1 PM substates-related bits, completion timeout controls, MSI/MSI-X tables, virtual-channel resources, ACS/PASID/ARI/LTR/TPH, data-link feature exchange, 16GT equalization, and margining readiness.
- BAR and power-management state includes resizable BAR size/control fields, power budget data and capability fields, and DPA substate power-allocation entries.
- Per-lane state is represented by repeated equalization-control fields for lanes 0-15 in both standard and 16GT capability areas.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes this header and the sibling offset header for NBIO 7.2 register access.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` supplies the matching `reg...` address macros and `..._BASE_IDX` macros. This chunk only supplies field shifts and masks.
- AMDGPU register helper macros such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, and `REG_SET_FIELD` provide the actual register access and bitfield packing/unpacking semantics.
- Neighbor generated NBIO headers, including `nbio_7_7_0_sh_mask.h` and `nbio_7_11_0_sh_mask.h`, contain closely related field maps. They are useful for comparison, but this file is the authoritative map for NBIO 7.2.0 users.
- PCI/PCIe architectural definitions are implicit dependencies for field semantics: many names directly mirror standard PCIe capability, AER, ACS, PASID, ARI, TPH, DLF, 16GT PHY, and margining registers.

## Risks And Invariants

- The core invariant is exact generated-register-map fidelity. A one-bit shift or mask error can silently corrupt PCIe configuration, error handling, interrupt delivery, or link training behavior.
- Shift/mask pairs must remain synchronized. Automated checks should verify that each visible field has the expected partner, while accounting for chunk boundaries.
- The requested range begins in the middle of `BIF_CFG_DEV1_EPF1_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST`; only `NEXT_PTR_MASK` is visible here, so a chunk-local checker will report that group as incomplete unless it reads the previous chunk.
- The requested range ends after `BIF_CFG_DEV2_EPF0_0_MARGINING_PORT_STATUS`; the following lane margining control/status groups are outside this chunk and are required for the complete PCIe margining capability.
- Repeated TPH steering-table entries and lane-equalization entries are structurally regular. Copy/paste or generator drift in one lane/table index would compile but program the wrong lane or table slot.
- Similar-looking `DEV1_EPF1` and `DEV2_EPF0` macro families must not be interchanged. They describe different PCI device/function blocks even when many fields have identical PCIe-standard names and bit positions.
- Some fields intentionally use full-register masks such as `0xFFFFFFFFL`; width-based validation must not treat those as suspicious in header-log, TLP-prefix-log, BAR, MSI address, or scratch-style registers.

## Unresolved Cross-Chunk References

- The beginning of `BIF_CFG_DEV1_EPF1_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` is in the previous chunk, including its `CAP_ID`, `CAP_VER`, `NEXT_PTR`, and earlier mask definitions.
- Earlier `BIF_CFG_DEV1_EPF1_0` PCI config and PCIe capability definitions are outside this range; this chunk only contains the later capability tail for that function.
- The rest of `BIF_CFG_DEV2_EPF0_0` margining support follows after line 68487, starting with `BIF_CFG_DEV2_EPF0_0_LANE_0_MARGINING_LANE_CNTL` and lane status definitions.
- Absolute addresses and base indexes for all registers named here must be resolved from `nbio_7_2_0_offset.h`; this chunk cannot determine them on its own.
- The runtime paths that read or write these fields are outside the chunk. The visible source confirms inclusion from `amdgpu/nbio_v7_2.c`, but not every macro in this range has a direct textual use in that file.
