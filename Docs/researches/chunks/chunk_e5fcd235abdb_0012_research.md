# Chunk Research: chunk_e5fcd235abdb_0012

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 27130-29605

## Scope

This chunk is a generated-style register bitfield header segment for AMD NBIO 7.11.0 PCIe/BIF configuration-space registers. It contains only preprocessor constants: `*_SHIFT` bit offsets and `*_MASK` bit masks for fields in two adjacent PCIe endpoint-function address blocks:

- Continuation of `BIF_CFG_DEV0_EPF0_0`, starting inside its PCIe resizable BAR extended capability at `PCIE_BAR2_CNTL`.
- Start and most of the early/mid configuration space for `BIF_CFG_DEV0_EPF1_0`, introduced by `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`.

No functions, structs, runtime code, inline helpers, or include dependencies are declared in this slice.

## API Surface

The public surface is a large set of macro names consumed by AMDGPU/NBIO register access code and by any generated register helpers that construct values with field shifts and masks.

Major `BIF_CFG_DEV0_EPF0_0` register families visible here:

- Resizable BAR capability controls for BAR2-BAR6: `PCIE_BAR*_CAP`, `PCIE_BAR*_CNTL`.
- Power budgeting: `PCIE_PWR_BUDGET_ENH_CAP_LIST`, `PCIE_PWR_BUDGET_DATA_SELECT`, `PCIE_PWR_BUDGET_DATA`, `PCIE_PWR_BUDGET_CAP`.
- Dynamic Power Allocation: `PCIE_DPA_*`, including capability, status/control, latency indicator, and per-substate power allocation 0-7.
- Secondary PCIe and equalization: `PCIE_SECONDARY_ENH_CAP_LIST`, `PCIE_LINK_CNTL3`, `PCIE_LANE_ERROR_STATUS`, `PCIE_LANE_0..15_EQUALIZATION_CNTL`.
- ACS/ATS/Page Request/PASID/Multicast/LTR/ARI/SR-IOV/Data Link Feature/16GT PHY capabilities.
- PCIe margining port and lane control/status for lanes 0-15.
- VF resizable BAR capability and control for VF BAR1-VF BAR6.
- Routing and GPU IOV vendor-specific capability: `PCIE_RTR_ENH_CAP_LIST`, `RTR_DATA1`, `RTR_DATA2`, `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_GPUIOV`.

Major `BIF_CFG_DEV0_EPF1_0` register families visible here:

- Standard PCI config header fields: vendor/device IDs, command/status, revision/class, cache/latency/header/BIST, BAR1-BAR6, adapter/ROM/capability pointer, interrupt/min grant/max latency.
- Vendor, PMI, PCIe, MSI, MSI-X, vendor-specific, device serial number, and advanced error reporting capabilities.
- PCIe device/link capability/control/status, including PCIe capability v2 fields such as atomic ops, LTR, OBFF, ten-bit tags, lane margining, IDE, flit mode, and emergency power reduction bits.
- AER uncorrectable/correctable status, masks, severity, ECRC/multi-header controls, header logs, and TLP prefix logs.
- Resizable BAR, power budget, DPA, secondary/equalization, ACS, ATS, Page Request, PASID, Multicast, LTR, ARI, SR-IOV, DLF, and 16GT PHY capability families.
- The chunk ends after `BIF_CFG_DEV0_EPF1_0_LANE_6_EQUALIZATION_CNTL_16GT`; lanes 7-15 continue in the next chunk.

## Control Flow

There is no executable control flow. The logical flow is the PCI/PCIe configuration capability order encoded as comments and macro groups:

1. EPF0 extended capabilities continue from a prior chunk with resizable BAR controls.
2. EPF0 proceeds through optional PCIe extended capabilities: power budget, DPA, secondary/equalization, ACS, ATS, PRI, PASID, multicast, LTR, ARI, SR-IOV, DLF, 16GT PHY, margining, VF resizable BAR, routing, and vendor-specific GPU IOV.
3. The file switches to the EPF1 address block and defines standard config header fields first.
4. EPF1 then walks through conventional and extended PCIe capabilities, from MSI/MSI-X and AER through BAR sizing, power, virtualization, link feature, and 16GT PHY registers.

Consumers normally combine these constants with MMIO/config-space read-modify-write helpers. The intended usage pattern is `field = (reg & FIELD_MASK) >> FIELD_SHIFT` for reads and `(value << FIELD_SHIFT) & FIELD_MASK` for writes.

## State Model

The state represented by this chunk is hardware register state in PCIe endpoint-function configuration space, not C memory state. Important classes of state include:

- Enable/control bits: command register enables, PCIe device/link control, MSI/MSI-X enables, DPA substate control, ACS/ATS/PASID/ARI/SR-IOV controls, DLF exchange enable, and 16GT equalization controls.
- Capability descriptors: repeated `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields describe the extended capability chain for both EPF0 and EPF1.
- Status/error latches: PCI status, device/link status, AER correctable and uncorrectable status, page request status, lane error status, DPA status, margining status, parity mismatch status, and 16GT link status.
- Address/resource state: BAR masks and resizable BAR size/index fields, SR-IOV VF BAR base addresses, ROM base address, MSI/MSI-X table/PBA locations, multicast address/mask windows, and routing data.
- Per-lane state: 8GT equalization presets/hints for lanes 0-15, 16GT downstream/upstream TX presets, and lane margining control/status payload fields.

The macro suffix convention is regular: each register comment is followed by one or more `REGISTER__FIELD__SHIFT` definitions and matching `REGISTER__FIELD_MASK` definitions. Empty comments such as `PCIE_SRIOV_STATUS` appear without field macros in this range, implying no generated fields for that register here.

## Dependencies

This chunk has no local include or compile-time dependencies beyond the C preprocessor. It depends structurally on the companion register-address header that defines the actual register offsets for the same `BIF_CFG_DEV0_EPF0_0_*` and `BIF_CFG_DEV0_EPF1_0_*` names, likely the matching NBIO 7.11.0 offset/header file in the same generated ASIC register directory.

Downstream code depends on exact macro spelling and bit positions. The `_MASK` values assume the same register width and field layout as the hardware specification used to generate this file. The trailing `L` integer suffix is part of the generated style and affects literal type selection in C expressions.

## Risks

- Manual edits are high risk because this file is dense generated hardware data; a one-bit shift or mask error can silently corrupt PCIe capability programming.
- The chunk begins mid-register-family at EPF0 `PCIE_BAR2_CNTL`; BAR capability context for BAR1 and `PCIE_BAR2_CAP` is in the previous chunk.
- The chunk ends mid-register-family at EPF1 lane 6 16GT equalization; lanes 7-15 are absent from this chunk and continue afterward.
- Repeated per-lane and per-BAR patterns make copy/paste mistakes hard to detect by review alone; automated comparison against generated source or hardware XML is safer.
- Some status registers are write-one-to-clear or hardware-latched in PCIe designs, but this header does not encode access type. Consumers must rely on the hardware spec or higher-level driver conventions.
- Capability-chain fields (`NEXT_PTR`) are only bit definitions; this chunk does not validate that capability offsets or chain ordering match actual PCI config layout.

## Unresolved Cross-Chunk References

- Previous chunk: EPF0 AER/log registers and the beginning of EPF0 resizable BAR support, including `PCIE_BAR_ENH_CAP_LIST`, `PCIE_BAR1_CAP`, `PCIE_BAR1_CNTL`, and `PCIE_BAR2_CAP`.
- Previous chunk likely also contains earlier EPF0 standard PCI config, MSI/MSI-X, PCIe base capability, and AER definitions needed for a complete EPF0 report.
- Next chunk: EPF1 `LANE_7_EQUALIZATION_CNTL_16GT` through `LANE_15_EQUALIZATION_CNTL_16GT` and any subsequent EPF1 margining/VF BAR/routing/vendor-specific capability definitions.
- Companion address/offset macros for all registers are outside this `_sh_mask.h` slice and are needed to identify the actual register addresses accessed with these masks.
