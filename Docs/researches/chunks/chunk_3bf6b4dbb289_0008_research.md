# Chunk Research: chunk_3bf6b4dbb289_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 17206-19683

## Scope

This chunk is a generated AMD NBIO 7.11.0 register shift/mask header slice. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries are visible in this range.

The visible content defines bitfield `__SHIFT` and `_MASK` constants for PCI configuration-space registers in NBIO BIF endpoint-function blocks:

- The chunk begins in the middle of `BIF_CFG_DEV0_EPF5_PCIE_ADV_ERR_CAP_CNTL`, continues through the tail of `DEV0_EPF5` advanced-error, BAR, power-budget, DPA, ACS, PASID, ARI, and RTR definitions.
- It then contains a full `addressBlock: nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp` section, covering standard PCI header fields, PM/PCIe/MSI/MSI-X/SATA/vendor-specific/AER/BAR/power/DPA/ACS/PASID/ARI/SR-IOV/VF resize-BAR/RTR fields for `BIF_CFG_DEV1_EPF1_*`.
- It contains the next `addressBlock: nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp`, covering the same broad endpoint-function shape for `BIF_CFG_DEV0_EPF6_*` through RTR timing data.
- It ends after the beginning of `addressBlock: nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`, with only `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, and the start of `STATUS` visible.

The requested range has 2,128 `#define` lines: 1,067 visible shift macros and 1,061 visible mask macros. These macros cover 341 register-name prefixes. By prefix, the chunk contains 243 `DEV0_EPF5` defines, 992 `DEV1_EPF1` defines, 878 `DEV0_EPF6` defines, and 15 `DEV0_EPF7` defines.

## APIs And Data Defined

The public API surface is generated macro data for register bit extraction and composition. Names follow the local convention:

- `BIF_CFG_<device>_<function>_<register>__<field>__SHIFT` gives the low-bit position of a field.
- `BIF_CFG_<device>_<function>_<register>__<field>_MASK` gives the bit mask for that field.

Major visible register groups include:

- Standard PCI configuration header fields: vendor/device IDs, command/status bits, revision/class codes, cache-line/latency/header/BIST, BARs, ROM base, capability pointer, interrupt line/pin, and min/max latency.
- Power management capability fields: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`, including PME support, D-state selection, PME status/enable, data select/scale, and bus-power clock-control flags.
- PCIe capability and link/device controls: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus PCIe capability 2 and link capability/control/status 2 fields.
- MSI and MSI-X capability fields: message-control flags, 32-bit and 64-bit address/data/mask/pending registers, MSI-X table and PBA BAR/offset fields.
- SATA capability/index/data fields visible for these endpoint functions.
- Vendor-specific enhanced capability fields: enhanced capability list, vendor-specific header, and two vendor-specific payload registers.
- PCIe Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, TLP header logs, and TLP prefix logs.
- Resizable BAR and VF resizable BAR fields: capability-list metadata, per-BAR supported-size masks, BAR index, total count, selected size, and upper supported-size bits.
- Power Budgeting and Dynamic Power Allocation fields: power-budget capability/data/select, DPA capability/status/control/latency indicator, and substate power allocation entries 0-7.
- Access Control Services, PASID, ARI, SR-IOV, and Readiness Time Reporting fields for the blocks where those capabilities are present.

The macros are compile-time data consumed by register access code and register-table macros. They do not themselves allocate storage or export symbols.

## Control Flow

There is no runtime control flow inside the chunk. The only ordering is generated declaration order, grouped by PCI capability and endpoint-function address block.

The typical consuming flow is indirect:

1. A C source includes `nbio_7_11_0_sh_mask.h` with the matching `nbio_7_11_0_offset.h`.
2. Driver code reads or writes an NBIO register by symbolic register name.
3. Helper macros use the `*_MASK` and `*__SHIFT` constants to extract, insert, or update fields in a 32-bit register value.
4. Hardware-visible behavior changes only when consumers use those constants in MMIO/config-space access paths.

In this repository, `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c` directly includes this sh/mask header and the matching offset header. `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c` include the matching offset header but not this sh/mask header in the visible include search.

## State And Data Effects

This chunk has no mutable software state. Its state impact is through hardware-register field definitions used elsewhere.

Consumer-visible state includes:

- PCI command/status bits such as memory access, bus mastering, SERR, interrupt disable, target/master abort status, and capability-list presence.
- PCIe link/device capability and control state such as max payload/request sizes, relaxed ordering, extended tags, no-snoop, error reporting enables, ASPM/L0s/L1 controls, link speed/width, slot clock configuration, equalization-related fields, and completion-timeout controls.
- Interrupt delivery state through MSI/MSI-X enablement, vector count, address/data, mask, pending, table, and PBA fields.
- Error reporting state through AER uncorrectable/correctable status, mask, severity, ECRC capability/control, first-error pointer, header log, and TLP prefix log fields.
- Virtualization and isolation state through ACS, PASID, ARI, SR-IOV, VF BAR, VF count, VF stride, page-size, and function-dependency fields where present.
- Power and readiness reporting state through PME, power budgeting, DPA substate allocation, and RTR reset/link-up/FLR/D3hot-to-D0 timing fields.

Because every value is a literal bit position or mask, the key invariant is that each shift aligns exactly with its mask and with the hardware register layout for NBIO 7.11.0.

## Dependencies

- Matching offsets live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`; this chunk does not define register addresses.
- Direct in-tree use of this specific sh/mask header is visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c`.
- The macros depend on AMDGPU register helper conventions that paste or reference names with `__SHIFT` and `_MASK` suffixes. Exact spelling is part of the API.
- Neighbor generated NBIO headers such as `nbio_7_9_0_sh_mask.h`, `nbio_7_7_0_sh_mask.h`, and `nbio_7_2_0_sh_mask.h` define related ASIC generations but are not interchangeable.
- Hardware semantics come from the PCI/PCIe capability layout and AMD NBIO register database used to generate this file; the generator/source database is not present in the chunk.

## Risks And Invariants

- This is generated hardware contract data. Hand edits to a numeric mask, shift, prefix, or field name can compile cleanly while causing incorrect register programming.
- Shift and mask pairs must stay synchronized. A field whose mask does not correspond to its shift will break field extraction and update helpers.
- Suffix consistency matters. Most field pairs are `__FIELD__SHIFT` and `__FIELD_MASK`; consumers may use token pasting, so even small naming deviations can be compile-time API breaks.
- Cross-function copy/paste regularity is high. `DEV1_EPF1` and `DEV0_EPF6` repeat many PCI capability shapes, but prefixes and capability presence differ; assuming all endpoint-function blocks are identical risks using a field that is absent or differently positioned in another function.
- Some masks intentionally leave gaps matching PCIe reserved bits. Dense-bit assumptions or automatic compaction would corrupt the layout.
- Status and error fields may be write-1-to-clear or otherwise side-effectful in hardware, but this header does not encode access policy. Consumers must not infer safe write behavior from the presence of masks alone.
- SR-IOV and VF resize-BAR fields appear in `DEV1_EPF1` in this chunk, while the visible `DEV0_EPF6` section reaches RTR without SR-IOV/VF resize-BAR groups. Cross-block consumers need to verify capability presence from offsets/capability lists, not from neighboring block patterns.

## Unresolved Cross-Chunk References

- Lines before 17206 contain the start of `BIF_CFG_DEV0_EPF5_PCIE_ADV_ERR_CAP_CNTL`, including at least the register comment and earlier shift/mask definitions for the same endpoint-function block.
- Lines after 19683 contain the rest of `BIF_CFG_DEV0_EPF7_STATUS` and the remaining `DEV0_EPF7` endpoint-function capability block.
- The include guard, file-level license/header context, and final `#endif` are outside this chunk.
- Register addresses and base indices are unresolved here and must be read from `nbio_7_11_0_offset.h`.
- Actual read/modify/write behavior, reset sequencing, and hardware access policy are outside the chunk, primarily in AMDGPU NBIO and related display resource code.
- Whole-file validation must compare this chunk with adjacent chunks to detect whether every visible `__SHIFT` has a matching `_MASK` and whether boundary registers split across chunks are complete.
