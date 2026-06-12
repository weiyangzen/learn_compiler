# Chunk Research: chunk_f0187fee3762_0063

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 150004-152439

## Scope

This chunk is a generated AMD NBIO 7.7.0 register field mask/shift header segment. It contains C preprocessor constants only: no functions, structs, executable statements, or runtime branches. The range defines 2,132 `#define` macros under 302 register comments.

The visible register namespace starts with `BIF_CFG_DEV1_EPF1_1_*` PCIe capability and enhanced-capability fields, then switches at line 150809 to the `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp` address block and defines `BIF_CFG_DEV2_EPF0_1_*` PCI configuration-space and PCIe extended-capability fields. The range ends on the `BIF_CFG_DEV2_EPF0_1_LANE_14_MARGINING_LANE_STATUS` comment; that register's field macros are outside this chunk.

## APIs And Register Families

The exported API is the macro namespace consumed by AMDGPU/NBIO code and generated register-access helpers. Each register comment is followed by paired field macros of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers combine these constants with register offsets from related `*_offset.h` headers to extract or update individual fields in NBIO PCI configuration registers.

The `BIF_CFG_DEV1_EPF1_1_*` portion covers the endpoint/function's PCIe capability and extended capability field layouts:

- PCIe capability, device capability/control/status, link capability/control/status, and PCIe capability 2 registers.
- MSI and MSI-X capability list, message-control, address/data, mask, pending, table, and PBA fields.
- SATA capability, index/data, vendor-specific PCIe extended capability, advanced error reporting, header/TLP-prefix logs, BAR capability/control, power budget, dynamic power allocation, ACS, PASID, and ARI fields.

The `BIF_CFG_DEV2_EPF0_1_*` portion starts with conventional PCI config header fields and then repeats many PCIe capability groups for device 2 endpoint function 0:

- Vendor/device ID, command/status, revision/class codes, cache/latency/header/BIST, BARs, ROM, capability pointer, interrupt, adapter ID, vendor capability, and PMI fields.
- PCIe capability, device/link capability/control/status, MSI/MSI-X, vendor-specific extended capability, VC/VC0/VC1 resources, AER status/mask/severity/logging, BAR, power budget, DPA, ACS, PASID, LTR, ARI, and data-link feature fields.
- Secondary PCIe extended capability fields for link control 3, lane error status, and 8 GT/s equalization control for lanes 0 through 15.
- 16 GT/s PHY capability fields including link capability/control/status, parity mismatch status, and lane 0 through 15 16 GT/s equalization controls.
- PCIe margining fields including port capability/status and lane margining control/status pairs for lanes 0 through 13, plus the `LANE_14_MARGINING_LANE_CNTL` fields and the trailing `LANE_14_MARGINING_LANE_STATUS` register comment.

## Control Flow

There is no runtime control flow. The effective structure is declarative:

1. A `//<REGISTER>` comment identifies a PCI config-space register.
2. One or more `__SHIFT` macros declare bit positions.
3. Matching `_MASK` macros declare the field bit masks.
4. Repeated PCIe capability layouts are emitted under different function prefixes, mainly `DEV1_EPF1` and `DEV2_EPF0`.
5. Per-lane groups repeat identical field layouts across lane numbers for equalization and margining.

The chunk boundary is semantically important: it starts cleanly at the `BIF_CFG_DEV1_EPF1_1_PCIE_CAP` comment, but ends immediately after the `BIF_CFG_DEV2_EPF0_1_LANE_14_MARGINING_LANE_STATUS` comment and before that status register's field definitions.

## State

This header has no mutable state. Its compile-time state is the set of preprocessor symbols injected into each translation unit that includes it.

The encoded state is hardware register field metadata:

- Field positions, such as PCIe link speed at low bits, device-control enables, AER error bits, capability-list IDs/versions/next pointers, and lane equalization presets.
- Field masks, with both 16-bit PCI config-style masks such as `0x8000L` and 32-bit extended-capability masks such as `0xFFF00000L`.
- Repeated capability structures across `BIF_CFG_DEV1_EPF1_1` and `BIF_CFG_DEV2_EPF0_1`, where many fields have the same shifts/masks but different macro prefixes.
- Per-lane state descriptions for PCIe equalization and margining. Equalization groups encode downstream/upstream TX preset and RX preset hint fields; margining groups encode receiver number, margin type, usage model, and payload fields or corresponding status fields.

Because these are global preprocessor names, an incorrect generated value changes every consumer that uses the affected symbolic field.

## Dependencies

This chunk depends on the surrounding generated ASIC register header set:

- Earlier lines define the header guard, generation context, preceding NBIO register families, and any address block metadata before `BIF_CFG_DEV1_EPF1_1_PCIE_CAP`.
- Later lines complete the `BIF_CFG_DEV2_EPF0_1_LANE_14_MARGINING_LANE_STATUS` fields and likely continue lane margining/status definitions.
- Related `nbio_7_7_0_offset.h` or similar offset headers provide register addresses; this `*_sh_mask.h` chunk only provides bit shifts and masks.
- AMDGPU NBIO code and generated register access macros provide the runtime read/modify/write behavior that uses these constants.
- Hardware semantics, reset values, access permissions, and write-one-to-clear behavior are not encoded here and must come from the hardware register database or driver code that uses the fields.

## Risks And Edge Cases

- The final register is incomplete in this chunk: `BIF_CFG_DEV2_EPF0_1_LANE_14_MARGINING_LANE_STATUS` appears only as a comment at line 152439, with no visible `__SHIFT` or `_MASK` macros until the next chunk.
- Repeated register layouts invite copy/paste or generator drift. A single lane or function with a mismatched shift/mask would compile normally but corrupt field extraction or updates.
- Masks use mixed apparent widths. Some PCI capability fields are 16-bit, while extended capability and status fields are 32-bit; consumers must apply them to the correct register width.
- Error-status and control fields may have side effects when written at runtime, but this chunk does not mark access mode or write semantics. Driver code must not infer write safety from the presence of a mask.
- Capability-list `NEXT_PTR` fields define PCIe extended capability traversal data. Incorrect values here would break capability discovery or table construction in generated consumers.
- Per-lane equalization and margining macros encode lane numbers in both register and field names. Any table-building code that derives symbols or indices must preserve lane-to-register alignment, especially around the chunk boundary between lane 14 and later lanes.

## Unresolved Cross-Chunk References

- The full file header, include guard, generator metadata, and earlier register blocks are outside this chunk.
- The register offsets matching these mask/shift macros are outside this file and need the corresponding NBIO offset header.
- The continuation of `BIF_CFG_DEV2_EPF0_1_LANE_14_MARGINING_LANE_STATUS`, plus later lane margining definitions if present, is in the next chunk.
- The start and complete context for the `BIF_CFG_DEV1_EPF1_1` device/function family are before this chunk; this range starts at its PCIe capability section rather than at the conventional PCI config header.
- Runtime users in AMDGPU/NBIO code, including any generated register tables, access helpers, or PCIe feature setup paths, are outside this header segment.
