# Chunk Research: chunk_dc5c2749ae19_0043

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 102529-104963

## Scope

This chunk is a generated AMD NBIO 7.0 shift/mask header slice. It contains only C preprocessor register-field constants and register-name/address-block comments; there are no functions, structs, enums, conditionals, loops, storage definitions, or executable statements.

The range starts in the middle of `BIF_CFG_DEV0_RC2_PCIE_LANE_11_EQUALIZATION_CNTL`, after some of that register's shift definitions and before its masks. It then completes the visible tail of the `DEV0_RC2` PCIe secondary/ACS area, covers the full visible `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` address block for `BIF_CFG_DEV1_RC2_*`, and starts the `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` address block for `BIF_CFG_DEV0_EPF0_3_*`. The requested range ends inside `BIF_CFG_DEV0_EPF0_3_PCIE_PAGE_REQ_STATUS`: the final visible line is the `STOPPED_MASK`, while `PRG_RESPONSE_PASID_REQUIRED_MASK` and following PRI/PASID registers continue after this chunk.

Within this requested window there are 2,148 `#define` lines and 281 visible `//BIF_CFG...` register comments, plus two visible address-block comments. Definitions follow the generated naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; the chunk defines bit positions and bit masks, not register offsets, reset values, or access helpers.

## APIs And Data Defined

The public API surface is the preprocessor macro namespace exported by `nbio_7_0_sh_mask.h`. Consumers include the header and refer to exact macro tokens for NBIO PCI/PCIe configuration-space register fields.

Visible `DEV0_RC2` tail:

- Completes lane equalization metadata for lanes 11-15, with fields for downstream/upstream TX preset, downstream/upstream RX preset hint, and reserved bit 15. Complete lane entries use shifts `0x0`, `0x4`, `0x8`, `0xc`, `0xf` with masks `0x000F`, `0x0070`, `0x0F00`, `0x7000`, `0x8000`.
- Defines ACS enhanced capability list, ACS capability, and ACS control fields for source validation, translation blocking, peer-to-peer redirect/egress behavior, upstream forwarding, direct translated P2P, and egress vector size.

Visible `DEV1_RC2` root/bridge configuration block:

- Standard PCI config identity/class/header fields: vendor/device IDs, command/status, revision/program/sub/base class, cache-line/latency/header/BIST, BAR1, bridge bus numbering, IO/memory/prefetchable windows, capability pointer, interrupt line/pin, bridge control, and external bridge control.
- Power-management capability fields: PMI capability list, PM capability bits, and PM status/control fields such as power state, PME enable/status, data select/scale, bus power enable, and no-soft-reset.
- PCIe capability fields: capability list/header, device capability/control/status, link capability/control/status, slot/root capability/control/status, and the PCIe Capability 2 generation fields for atomic operations, completion timeout, ARI, IDO, LTR, OBFF, end-to-end TLP prefixes, and link equalization/status.
- Interrupt capabilities: MSI capability list/control/address/data, 64-bit data, SSID capability, MSI map capability and address fields.
- Extended PCIe capabilities: vendor-specific capability/header/scratch registers, virtual channel capability/control/status and VC0/VC1 resources, device serial number, Advanced Error Reporting status/mask/severity/control/header logs/root error fields/TLP prefix logs, secondary PCIe extended capability, lane error status, per-lane equalization controls for lanes 0-15, and ACS list/capability/control fields.

Visible `DEV0_EPF0_3` endpoint-function configuration block:

- Standard endpoint PCI config fields: vendor/device IDs, command/status, revision/class fields, cache-line/latency/header/BIST, BAR1-BAR6, adapter/subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, max latency, and vendor capability list.
- Endpoint PM and PCIe fields: PM capability/status/control; PCIe capability list/header; device/link capability/control/status; PCIe capability 2 fields for timeout, ARI, atomic operations, IDO, LTR, OBFF, TPH completion, and TLP prefix behavior.
- MSI/MSI-X fields: MSI capability/control/address/data/mask/pending variants, MSI-X capability/control/table/PBA fields.
- Endpoint extended PCIe capability fields: vendor-specific capability/header/scratch, VC capability and VC0/VC1 resources, device serial number, AER status/mask/severity/control/header logs/TLP prefix logs, BAR enhanced capability and BAR1-BAR6 size/index controls, power-budgeting registers, DPA capability/status/control and substate power allocation registers, secondary PCIe extended capability, link control 3, lane error status, lane 0-15 equalization controls, ACS, ATS, and PRI page-request list/control/status fields through the partial page-request status register.

## Control Flow

There is no runtime control flow in this chunk. Its behavior is compile-time substitution:

1. AMDGPU/NBIO code includes `nbio_7_0_sh_mask.h` together with companion NBIO 7.0 register address/default headers.
2. Driver code selects a register address from another generated header or from a register table.
3. Register access helpers combine a field value with the matching `__SHIFT` and `_MASK` macros to pack writes, preserve unrelated bits, or decode reads.
4. Hardware-visible behavior occurs only in the external MMIO/SMN/config-space access path; this header itself performs no reads or writes.

In-tree includes visible outside this chunk are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.

## State And Data Effects

- The chunk defines no mutable C state and has no direct side effects.
- The constants describe hardware register bit layout for NBIO 7.0 PCIe root-complex and endpoint-function configuration registers.
- Consumer writes using these macros can affect PCI command enables, bus-mastering, memory/IO decode, bridge windows, interrupt enables, power-management state, PCIe link control, completion timeout behavior, FLR initiation, atomic operation routing, ARI/LTR/OBFF/IDO controls, MSI/MSI-X setup, AER masks/severity/reporting, VC resource configuration, BAR sizing controls, DPA substates, lane equalization presets, ACS isolation behavior, ATS enablement, and PRI page-request control.
- Consumer reads using these macros can decode PCI status/error bits, class/header information, link speed/width/training/status, slot/root status, MSI/MSI-X capability state, AER status/logging, lane error/equalization state, ACS/ATS/PRI capabilities, and endpoint BAR/DPA capability fields.
- Reserved fields are represented explicitly where the generated register database exposes them. These entries preserve bit layout but do not imply those bits are safe for software to set.

## Dependencies

- `nbio_7_0_sh_mask.h` supplies the surrounding include guard and the rest of the generated NBIO 7.0 field namespace outside this line range.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h` contains matching default-value macros for the same visible address blocks, including `smnBIF_CFG_DEV1_RC2_*_DEFAULT` and `smnBIF_CFG_DEV0_EPF0_3_*_DEFAULT`.
- Other companion NBIO 7.0 headers in the same directory, such as `nbio_7_0_offset.h` and `nbio_7_0_smn.h`, are needed to resolve actual register addresses or address-space details where available.
- Runtime access depends on AMDGPU/NBIO register helpers, SMN/MMIO/config-space access conventions, and higher-level initialization/error-handling paths outside this generated header.
- The register comments show address-block boundaries, but this chunk alone does not define C objects for those blocks; the comments are metadata for generated naming organization.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong shift or mask compiles cleanly but can route data to the wrong PCIe configuration bit, potentially changing link behavior, interrupt delivery, error reporting, address decoding, isolation, or IOMMU-related capabilities.
- Macro token names are ABI-like for generated driver code. Renaming a register, field, device/function prefix, or suffix can break token-pasting consumers even when the numeric literal is unchanged.
- The chunk starts mid-register at `BIF_CFG_DEV0_RC2_PCIE_LANE_11_EQUALIZATION_CNTL`; local validators will see orphan masks and late shift fields unless they include the previous chunk.
- The chunk ends mid-register at `BIF_CFG_DEV0_EPF0_3_PCIE_PAGE_REQ_STATUS`; local validators will not see `PRG_RESPONSE_PASID_REQUIRED_MASK` in this range.
- Repetition across lanes 0-15 and across `DEV0_RC2`, `DEV1_RC2`, and `DEV0_EPF0_3` namespaces is intentional generated hardware metadata, not duplicate dead code.
- Some masks are 16-bit PCI config fields while many endpoint/root-complex fields use 32-bit masks. Consumers must use the correct register width and read-modify-write discipline from the surrounding access layer.
- Capability list `NEXT_PTR` fields and enhanced-capability headers describe hardware capability chaining, but this chunk cannot prove the actual runtime capability order without the companion address/default data and device-specific programming model.
- Security-sensitive fields appear here, especially ACS, ATS, PASID-adjacent PRI, peer-to-peer redirect, and translation-blocking controls. Misprogramming them can affect DMA isolation or address translation behavior even though this header only exposes constants.

## Unresolved Cross-Chunk References

- Lines before 102529 contain the comment and earlier shift definitions for `BIF_CFG_DEV0_RC2_PCIE_LANE_11_EQUALIZATION_CNTL`, plus earlier `DEV0_RC2` PCIe capability/register groups.
- Lines after 104963 complete `BIF_CFG_DEV0_EPF0_3_PCIE_PAGE_REQ_STATUS` and continue with outstanding page request capacity/allocation, PASID enhanced capability/capability/control, and likely later endpoint-function register metadata.
- Actual register offsets, SMN addresses, reset/default values, access permissions, and side-effect behavior are outside this shift/mask slice.
- Runtime users of most individual `BIF_CFG_DEV1_RC2_*` and `BIF_CFG_DEV0_EPF0_3_*` field macros are not visible in this chunk; the report can identify the hardware field surface but not every call path that programs it.
- The relationship between `DEV1_RC2` root-complex capability defaults and the endpoint `DEV0_EPF0_3` capability chain requires companion generated headers and NBIO initialization code outside this local range.
