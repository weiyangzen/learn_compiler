# Chunk Research: chunk_2faaa7b4dff4_0031

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 73621-76046

## Scope

This chunk is part of a generated AMD NBIO register mask header. It contains C preprocessor macros only: `#define` constants for register bit shifts and bit masks. There are no functions, structs, executable statements, includes, or local storage declarations in this range.

The range covers 2,137 macro definitions and 281 comment lines. The macro families are all under `BIF_CFG_DEV0_EPF0_*`, describing PCI/PCIe configuration-space fields for SR-IOV virtual functions:

- Tail of `VF22`, starting mid-register at `BIF_CFG_DEV0_EPF0_VF22_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST__NEXT_PTR_MASK`, then the rest of VF22's vendor-specific, AER, ATS, and ARI capability masks.
- Complete repeated blocks for `VF23`, `VF24`, and `VF25`.
- Beginning of `VF26`, from `VENDOR_ID` through `BASE_ADDR_4`.

## API Surface

The exported API is the macro namespace consumed by AMD GPU/NBIO code that needs to encode, decode, mask, or update PCIe config fields. Each register field generally has two macros:

- `<REGISTER>__<FIELD>__SHIFT`, the starting bit position.
- `<REGISTER>__<FIELD>_MASK`, the bit mask for that field.

For full-width register payloads, the mask is commonly `0xFFFFFFFFL`; for byte/word PCI config fields, masks such as `0xFFL` and `0xFFFFL` are used. Multi-field registers use masks matching PCI/PCIe layout, for example capability-list IDs/version/next-pointer fields use `0x0000FFFFL`, `0x000F0000L`, and `0xFFF00000L`.

Major register groups visible in the complete VF23-VF25 blocks include:

- Standard PCI config header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, `INTERRUPT_LINE`, `INTERRUPT_PIN`, `MIN_GRANT`, and `MAX_LATENCY`.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI/MSI-X fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data/mask/pending registers and their 64-bit variants, plus `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- Extended PCIe capabilities: vendor-specific capability headers and scratch registers, AER capability list/status/mask/severity/capability-control/header-log/TLP-prefix-log registers, ATS capability/control registers, and ARI capability/control registers.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is lexical organization:

1. VF22 capability tail continues from a previous chunk.
2. `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf23_bifcfgdecp` introduces VF23 at line 73860.
3. `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf24_bifcfgdecp` introduces VF24 at line 74556.
4. `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf25_bifcfgdecp` introduces VF25 at line 75252.
5. `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf26_bifcfgdecp` introduces VF26 at line 75948 and continues past this chunk.

Consumer code performs the actual reads/writes and bit manipulation elsewhere, typically by applying these masks and shifts to MMIO/config-space register values.

## State

This header chunk holds compile-time constants only. It does not allocate or mutate driver state. The state modeled by the constants is external hardware/configuration state for NBIO/BIF PCIe virtual-function config space.

Relevant modeled state categories include:

- Enable and status bits in PCI `COMMAND`/`STATUS`.
- BAR and ROM address fields.
- Interrupt routing and MSI/MSI-X enable, mask, table, PBA, and pending state.
- PCIe link/device capability and control fields, including relaxed ordering, no-snoop, max payload/read request, link speed/width, ASPM, common clock, retrain, slot clock, and related status bits.
- AER correctable/uncorrectable error status, masks, severity, header logs, and TLP prefix logs.
- ATS and ARI capability/control state for address translation and alternative routing ID behavior.

## Dependencies

This chunk depends on the broader generated header contract:

- Unique macro names across `nbio_2_3_sh_mask.h`.
- Matching address/register-name definitions in companion NBIO headers, especially register offset headers for the same ASIC/register block.
- Consumer-side helper macros or inline functions that combine `*_MASK` and `*_SHIFT` values to extract or compose fields.
- PCIe architectural definitions implied by the register field names, including PCI config header, PCIe capability, MSI/MSI-X, AER, ATS, ARI, and vendor-specific extended capability layouts.

There are no direct C include dependencies introduced here because this range contains only macro definitions.

## Risks

- The file is generated and highly repetitive. Manual edits risk subtle mismatches between a field's `__SHIFT` and `_MASK`, or between equivalent VF blocks.
- The range starts in the middle of the VF22 vendor-specific enhanced capability register. The corresponding `CAP_ID` and `CAP_VER` macros for `BIF_CFG_DEV0_EPF0_VF22_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST` are outside this chunk.
- The range ends inside the VF26 standard PCI header block at `BASE_ADDR_4`; later VF26 fields are outside this chunk.
- Most masks use `L`-suffixed constants. On typical supported kernel builds this is conventional, but consumers must still avoid signed-width assumptions when combining full-width masks such as `0xFFFFFFFFL`.
- Because VF23, VF24, and VF25 are mechanically identical patterns with only the VF number changed, duplicate-generation errors would be hard to spot by inspection unless compared against the source register database or companion offset header.

## Unresolved Cross-Chunk References

- Previous chunk: contains the beginning of VF22 and the first five macros for `BIF_CFG_DEV0_EPF0_VF22_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`; this chunk starts with only its `NEXT_PTR_MASK`.
- Next chunk: contains the remainder of VF26 after `BIF_CFG_DEV0_EPF0_VF26_0_BASE_ADDR_4`, likely including `BASE_ADDR_5`, `BASE_ADDR_6`, remaining standard PCI fields, PCIe capability groups, MSI/MSI-X groups, AER, ATS, and ARI groups.
- Companion source needed for full semantic mapping: the corresponding `*_offset.h` or register-address header that maps these field masks to numeric register addresses.
- Consumer code not visible here determines whether status bits are read-only, write-one-to-clear, writable controls, or capability constants.
