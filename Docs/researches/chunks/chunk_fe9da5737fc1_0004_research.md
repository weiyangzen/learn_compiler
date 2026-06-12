# Chunk Research: chunk_fe9da5737fc1_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 7398-9857

## Scope

This chunk is a generated AMD NBIO 7.7.0 register field-mask header slice. It contains C preprocessor constants only: `__SHIFT` bit positions and `_MASK` bit masks for BIF PCI configuration-space registers. There are no functions, structs, enums, inline helpers, conditionals, storage objects, executable statements, direct register reads, or direct register writes in this range.

The visible range starts at the last mask in `BIF_CFG_DEV0_EPF1_LANE_5_EQUALIZATION_CNTL_16GT`, continues through the rest of the visible EPF1 lane equalization, margining, and VF resizable-BAR fields, then contains complete generated PCI/PCIe capability maps for `BIF_CFG_DEV0_EPF2_*` and `BIF_CFG_DEV0_EPF3_*`. It ends after the first three shift definitions for `BIF_CFG_DEV0_EPF4_COMMAND`, so EPF4 is only a boundary fragment here.

The range defines 2,138 macros: 375 under `BIF_CFG_DEV0_EPF1_*`, 878 under `BIF_CFG_DEV0_EPF2_*`, 878 under `BIF_CFG_DEV0_EPF3_*`, and 7 under `BIF_CFG_DEV0_EPF4_*`.

## APIs And Data Defined

The public API surface is the macro namespace consumed by register access code and generated register tooling:

- `BIF_CFG_DEV0_EPF<N>_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF<N>_<REGISTER>__<FIELD>_MASK`

Visible EPF1 content includes:

- Tail of lane equalization presets for 16 GT/s, beginning with `LANE_5_USP_16GT_TX_PRESET_MASK` and then lanes 6 through 15 with downstream/upstream 4-bit TX preset fields.
- PCIe margining enhanced capability list, port capability/status, and per-lane margining control/status registers for lanes 0 through 15. Each lane control/status pair exposes receiver number, margin type, usage model, and margin payload fields.
- VF resizable BAR enhanced capability list and BAR1 through BAR6 capability/control fields, including supported size masks, BAR index, total count, selected size, and upper supported-size bits.

The EPF2 address block (`nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`) is complete within this chunk. It covers:

- Standard PCI configuration header fields: vendor/device IDs, command/status, revision/class code, cache line, latency, header/BIST, BAR1 through BAR6, CIS pointer, adapter ID, ROM base, capability pointer, interrupt line/pin, and latency grant fields.
- Vendor capability, writable adapter ID, power-management capability/status-control, SBRN, FLADJ, DBESL/DBESLD, PCIe capability, device capability/control/status, link capability/control/status, and second-generation device/link capability/control/status registers.
- MSI and MSI-X capability fields, including message control, address/data, masks, pending bits, table, and PBA descriptors.
- SATA capability/index/data register fields.
- PCIe vendor-specific enhanced capability and header fields.
- Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs.
- Resizable BAR, power budgeting, Dynamic Power Allocation, Access Control Services, PASID, and Alternative Routing-ID Interpretation extended capability fields.

The EPF3 address block (`nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`) mirrors the EPF2 layout and field names with the `BIF_CFG_DEV0_EPF3_*` prefix. The field structure is effectively parallel to EPF2: standard PCI config header, PM/PCIe/MSI/MSI-X/SATA/vendor-specific/AER/resizable BAR/power budget/DPA/ACS/PASID/ARI fields.

The EPF4 fragment begins `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp` and defines complete vendor/device ID field macros plus only the first three `COMMAND` shift macros: I/O access enable, memory access enable, and bus-master enable.

## Control Flow

There is no runtime control flow in this chunk. The apparent ordering is generated register-map order:

1. Finish the EPF1 lane equalization sequence.
2. Emit EPF1 PCIe margining capability fields for all 16 lanes.
3. Emit EPF1 VF resizable-BAR capability fields.
4. Emit the full EPF2 endpoint-function PCI configuration and extended capability map.
5. Emit the full EPF3 endpoint-function PCI configuration and extended capability map.
6. Begin EPF4 standard PCI configuration fields, stopping mid-`COMMAND`.

Any runtime sequencing, such as link setup, capability discovery, interrupt configuration, AER handling, PASID/ACS policy, or BAR sizing, is in consumer C code. This header only supplies the bit positions and masks that make those accesses compile.

## State And Data Effects

This chunk has no direct state effects. Including it does not allocate memory, mutate driver state, access MMIO, access PCI config space, take locks, or perform I/O.

The constants indirectly describe mutable hardware state and configuration fields. Consumers can use these masks to extract or program PCI command/status bits, power-management state, PCIe device/link controls, MSI/MSI-X setup, SATA capability state, AER status/masks/severity, resizable BAR sizing, power budgeting, DPA substate controls, ACS routing/isolation policy, PASID enablement, ARI function-group controls, PCIe margining commands/status, and lane equalization presets.

Most visible fields are standard low-width PCI/PCIe bitfields encoded as 8-, 16-, or 32-bit masks with `L` suffixes. Repeated lane, BAR, and substate groups use regular generated naming where the lane/BAR/substate index is embedded in both the register token and field token.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` directly includes this header.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h` is the sibling register offset namespace for the same NBIO generation. Consumers need those offsets or other address definitions to pair these field masks with actual registers.
- AMDGPU register helpers and field helpers in consumer code decide how these `__SHIFT` and `_MASK` constants are applied. This chunk itself does not define helper macros such as read/modify/write operations.
- PCIe architectural meaning comes from hardware metadata and PCI/PCIe specifications, not from this header. The generated names expose intent, but access permissions, sticky bits, write-one-to-clear behavior, and side effects are external.

## Risks And Invariants

- EPF2 and EPF3 are highly symmetric. Prefix drift, missing fields, or mismatched masks between these two blocks could compile cleanly while making two endpoint functions behave differently.
- Lane-indexed EPF1 margining and equalization fields must remain aligned across lanes. Off-by-one lane naming errors are hard to detect from C type checking because every symbol is only a macro.
- Capability-list fields use common `CAP_ID`, `CAP_VER`, and `NEXT_PTR` layouts. Incorrect masks can break software walking PCIe extended capability chains.
- AER status/mask/severity fields include many similarly named error bits. A wrong mask can invert handling between reporting, masking, and severity classification paths.
- ACS and PASID fields affect isolation and address-space tagging policy. Misprogramming through these masks can have security and DMA-routing consequences even though this file is data-only.
- BAR and VF resizable-BAR masks describe address sizing and supported-size encodings. Incorrect field widths can lead consumers to choose unsupported BAR sizes or corrupt adjacent control bits.
- This file is generated-style content. Manual edits risk desynchronizing it from the offset header, hardware register database, and repeated EPF blocks.

## Unresolved Cross-Chunk References

- Lines before 7398 contain the start of `BIF_CFG_DEV0_EPF1_LANE_5_EQUALIZATION_CNTL_16GT`, including its register comment and earlier lane 5 shift/mask macros. This chunk only sees the final `LANE_5_USP_16GT_TX_PRESET_MASK`.
- Earlier EPF1 standard PCI/PCIe capability definitions are outside this chunk. The EPF1 section here is only the tail covering lane equalization, margining, and VF resizable BAR.
- Lines after 9857 complete `BIF_CFG_DEV0_EPF4_COMMAND` with the remaining command shifts and all command masks, then likely continue the rest of EPF4's PCI/PCIe capability map.
- Actual register offsets for all visible `BIF_CFG_DEV0_EPF*` tokens are not in this chunk; they must be resolved through `nbio_7_7_0_offset.h` or related generated address metadata.
- Runtime read/write semantics for each bitfield are unresolved here and must be checked in hardware documentation or the AMDGPU consumers that use these macros.
