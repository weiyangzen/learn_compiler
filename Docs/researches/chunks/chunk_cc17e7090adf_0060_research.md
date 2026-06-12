# Chunk Research: chunk_cc17e7090adf_0060

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 143557-146030

## Scope

This chunk is a generated AMD NBIO 7.2 register shift/mask header slice. It contains C preprocessor constants only, not executable code. The exported API is the macro namespace for PCI/PCIe configuration-space register fields under `BIF_CFG_DEV0_EPF7_1_*` and `BIF_CFG_DEV1_EPF0_1_*`, where each field normally has a `__SHIFT` bit position and a `_MASK` bit mask.

The range starts in the middle of `BIF_CFG_DEV0_EPF7_1_DEVICE_CAP2`: the `__SHIFT` definitions for that register are in the previous chunk, while this chunk begins with its masks. It then finishes the `DEV0_EPF7` PCIe capability and extended capability field definitions, including TPH steering table entries 0-63. At line 144521 it enters `addressBlock: nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, defines the conventional PCI header and PCIe capability fields for `DEV1_EPF0`, and ends inside `BIF_CFG_DEV1_EPF0_1_PCIE_TPH_ST_TABLE_51` after the two shift definitions but before the two masks.

## APIs And Data Defined

- Defines 2,116 preprocessor macros in this line range, including 1,049 `__SHIFT` macros and 1,067 `_MASK` macros. The higher mask count is due to the chunk starting with `DEVICE_CAP2` masks whose shifts are just before the boundary.
- Completes `BIF_CFG_DEV0_EPF7_1` PCIe capability structures for device control/status 2, link capability/control/status 2, MSI, MSI-X, vendor-specific enhanced capability, advanced error reporting, BAR enhanced capabilities, power budget, DPA, ACS, PASID, ARI, TPH requester capability/control, and TPH steering table entries 0-63.
- Starts a new `BIF_CFG_DEV1_EPF0_1` address block and defines standard PCI configuration header fields: vendor/device IDs, command/status, revision/class fields, cache/latency/header/BIST, base address registers, adapter/ROM/capability pointers, interrupt fields, vendor capability, power-management capability/status, and USB-style SBRN/FLADJ/DBESL fields.
- Defines `DEV1_EPF0` PCIe capability fields: PCIe capability list/capability register, device capability/control/status, link capability/control/status, device capability/control/status 2, link capability/control/status 2, MSI, MSI-X, vendor-specific capability, virtual channel capability and VC0/VC1 resource controls/status, advanced error reporting, BAR enhanced capability, power budget, DPA, secondary PCIe capability/link control 3/lane error status/lane equalization controls 0-15, ACS, PASID, LTR, ARI, and TPH requester capability/control.
- Defines repeated `DEV1_EPF0` TPH steering table entries 0-50 completely, with each table register split into `TPH_ST_LOWER_ENTRY` at shift `0x0` and mask `0x00FFL`, and `TPH_ST_UPPER_ENTRY` at shift `0x8` and mask `0xFF00L`. Entry 51 is incomplete in this chunk because only its two shifts are visible.

## Control Flow

There is no runtime control flow in this chunk. The file provides compile-time constants for other AMDGPU driver code.

The implicit consumer flow is:

- Driver code includes the NBIO 7.2 register address and shift/mask headers for an ASIC variant.
- Register helper macros or direct bitfield code combine these `__SHIFT` and `_MASK` constants with values before MMIO/config-space writes, or use them to extract fields after reads.
- PCIe setup, enumeration support, interrupt setup, power-management handling, error-reporting support, virtualization/IOMMU-related capabilities, and link-training/equalization paths consume the relevant fields for the selected endpoint/function namespace.

## State And Data Effects

- The chunk declares no storage and directly mutates no C state or hardware state.
- The macros indirectly define how callers read and write PCI/PCIe configuration state. Examples include enabling memory/bus mastering via command bits, interpreting link speed/width/status, configuring MSI/MSI-X, masking AER errors, selecting DPA power allocation, controlling ACS/PASID/ARI/LTR/TPH capabilities, and reading lane equalization status.
- `BIF_CFG_DEV0_EPF7_1_*` and `BIF_CFG_DEV1_EPF0_1_*` are distinct generated namespaces for different NBIO BIF configuration blocks/functions. Reusing a field name with the wrong endpoint/function prefix would target a different hardware configuration instance when paired with the companion address macros.
- Many fields are 16-bit PCI config fields, but extended capabilities and logs use 32-bit masks such as `0xFFFFFFFFL`, so consumers must use the register width expected by the companion access path.

## Dependencies

- Depends on companion generated register offset/address headers for `nbio_7_2_0`, because this file only supplies field shifts and masks, not register addresses.
- Depends on AMDGPU/NBIO register access helpers that know how to pair a register address macro with these field macros for packing and unpacking values.
- Depends on the PCI/PCI Express specification for semantic meaning of standard capability fields such as command/status, MSI/MSI-X, AER, ACS, PASID, LTR, ARI, DPA, virtual channels, lane equalization, and TPH.
- Depends on the hardware register database used to generate this header for the authoritative field widths, reserved bits, and endpoint/function layout.
- Depends on adjacent chunks for complete register blocks at both boundaries: the preceding chunk has `DEV0_EPF7 DEVICE_CAP2` shifts; the following chunk has `DEV1_EPF0 PCIE_TPH_ST_TABLE_51` masks and subsequent TPH table entries.

## Risks And Invariants

- Manual edits are high risk because this is generated hardware ABI data. A bad shift or mask can compile cleanly while corrupting PCIe config writes or decoding status incorrectly.
- Complete field definitions should retain paired `__SHIFT` and `_MASK` macros with identical prefixes. Boundary exceptions in this chunk are expected for `DEV0_EPF7 DEVICE_CAP2` and `DEV1_EPF0 PCIE_TPH_ST_TABLE_51`.
- Repeated table and lane definitions must remain mechanically consistent. TPH steering table entries use the same two 8-bit fields, and lane equalization controls 0-15 use repeated downstream/upstream preset/hint fields.
- Capability-list fields combine `CAP_ID`, version, and `NEXT_PTR` fields. Incorrect masks can break capability traversal or cause code to parse the wrong extended capability.
- Control fields such as command bits, MSI/MSI-X enable bits, AER masks/severity bits, ACS controls, PASID enable/exec/no-priv controls, ARI forwarding, DPA controls, and TPH enable fields have side effects when written by consumers. Callers must preserve unrelated bits and respect hardware sequencing.
- Reserved or unnamed bit gaps are implicit in the masks. Consumers should not synthesize writes outside the provided masks unless preserving readback values for read-modify-write operations.

## Unresolved Cross-Chunk References

- Lines before 143557 contain the `BIF_CFG_DEV0_EPF7_1_DEVICE_CAP2__*__SHIFT` definitions that pair with the first masks in this chunk.
- Lines after 146030 contain `BIF_CFG_DEV1_EPF0_1_PCIE_TPH_ST_TABLE_51__TPH_ST_LOWER_ENTRY_MASK`, `BIF_CFG_DEV1_EPF0_1_PCIE_TPH_ST_TABLE_51__TPH_ST_UPPER_ENTRY_MASK`, and later `DEV1_EPF0` TPH steering table entries.
- The companion address macros for all registers in this slice are outside this `*_sh_mask.h` chunk.
- Actual call sites that program NBIO PCIe configuration, link state, MSI/MSI-X, AER, ACS/PASID/ARI/LTR/TPH, DPA, virtual channel, and lane equalization behavior are outside this generated header.
- Legal enumerated values and reset/access attributes for many multi-bit fields are not visible here; they require the hardware register spec, generated address/default metadata, or the higher-level AMDGPU code that uses these macros.
