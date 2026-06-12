# Chunk Research: chunk_8a2f02c79b93_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 9788-12212

## Scope

This chunk is a generated AMD NBIO 7.2.0 register-offset header slice. It contains only preprocessor `#define` constants and address-block comments for BIF/PCIe configuration-space registers. There are no C functions, structs, enums, includes, conditionals, or executable statements in this line range.

The chunk starts in the middle of the `DEV0_EPF3` endpoint-function block at `regBIF_CFG_DEV0_EPF3_0_MSIX_TABLE` and continues through:

- The tail of `DEV0_EPF3`, from MSI-X table/PBA through PCIe vendor-specific, AER, BAR, power-budget, DPA, ACS, PASID, ARI, and TPH requester/ST table offsets.
- Complete `DEV0_EPF4`, `DEV0_EPF5`, `DEV0_EPF6`, and `DEV0_EPF7` address blocks.
- Complete `DEV1_EPF0` address block.
- The beginning of `DEV1_EPF1`, ending at `regBIF_CFG_DEV1_EPF1_0_PCIE_CAP`.

Visible address-block comments in this chunk identify these MMIO/config blocks:

- `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp`, base address `0x10144000`, macros beginning at offset `0x11000`.
- `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`, base address `0x10145000`, macros beginning at offset `0x11400`.
- `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp`, base address `0x10146000`, macros beginning at offset `0x11800`.
- `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`, base address `0x10147000`, macros beginning at offset `0x11c00`.
- `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, base address `0x10148000`, macros beginning at offset `0x12000`.
- `nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, base address `0x10149000`, macros beginning at offset `0x12400`.

All visible `_BASE_IDX` macros in this chunk are constant `5`, matching the register aperture/index used by these NBIO BIF configuration offsets.

## APIs and Data Surface

The public surface is a large set of C preprocessor symbols consumed by AMDGPU/NBIO code and register-access helper macros elsewhere in the driver tree. Each register symbol has the form:

- `regBIF_CFG_DEV<N>_EPF<M>_0_<REGISTER_NAME>`: register offset value.
- `regBIF_CFG_DEV<N>_EPF<M>_0_<REGISTER_NAME>_BASE_IDX`: register base-index selector, always `5` in this slice.

The macros model PCI configuration and PCIe extended capability registers for endpoint functions:

- Standard PCI config header fields: vendor/device ID, command/status, revision/class, cache line/latency/header/BIST, BARs, ROM BAR, capability pointer, interrupt line/pin, and latency/grant fields.
- Vendor, PM, PCIe, MSI, and MSI-X capabilities.
- PCIe vendor-specific capability and AER registers: uncorrectable/correctable status and masks, severity, AER control, header logs, and TLP prefix logs.
- BAR enhanced capability registers for BAR1 through BAR6.
- Power Budgeting and Dynamic Power Allocation registers.
- ACS, PASID, ARI, and TPH requester capability/register offsets.
- TPH ST table entries `0` through `63`, where pairs of table entries often share the same dword offset.

`DEV1_EPF0` has a larger visible surface than the `DEV0_EPF4` through `DEV0_EPF7` blocks. In addition to the common endpoint-function register set, it includes:

- PCIe VC extended capability and VC0/VC1 resource registers at offsets around `0x12044`.
- Secondary PCIe extended capability, link control 3, and lane error/equalization controls at offsets around `0x1209c`.
- LTR capability at offsets around `0x120c8`.
- DLF and 16GT PHY capability/status/control/parity/equalization registers at offsets around `0x12100`.
- PCIe lane margining capability and per-lane margining control/status registers for lanes `0` through `15`, ending at offset `0x12121`.

## Control Flow

There is no runtime control flow in this chunk. Inclusion of this header exposes constants to translation units that include it. Any functional behavior comes from external register accessor code that selects a macro and its `_BASE_IDX` companion to calculate or route MMIO/register-space accesses.

The only structural flow is generated ordering:

1. Continue the previous `DEV0_EPF3` address block.
2. Emit sequential endpoint-function blocks for `DEV0_EPF4` through `DEV0_EPF7`, each separated by an `addressBlock` comment and a base-address comment.
3. Emit `DEV1_EPF0`, which extends beyond the common endpoint block into VC, secondary PCIe, DLF, 16GT PHY, and margining capability offsets.
4. Begin `DEV1_EPF1` and stop mid-capability list.

## State and Layout

The state represented here is static hardware register layout, not mutable software state. Macro names encode the device/function namespace, and macro values encode the dword-style register offset used by AMD register access infrastructure.

Important layout traits visible in this chunk:

- Endpoint-function blocks advance in regular `0x400` macro-offset steps: `DEV0_EPF4` starts at `0x11000`, `DEV0_EPF5` at `0x11400`, `DEV0_EPF6` at `0x11800`, `DEV0_EPF7` at `0x11c00`, `DEV1_EPF0` at `0x12000`, and `DEV1_EPF1` at `0x12400`.
- Multiple logical fields intentionally share one dword offset because the PCI config-space register contains several fields. Examples include vendor/device ID sharing `+0x00`, command/status sharing `+0x01`, class-code fields sharing `+0x02`, DPA status/control sharing one offset, ACS cap/control sharing one offset, and PASID/ARI cap/control sharing one offset.
- TPH ST table macros map two numbered entries per dword offset, e.g. table `0` and `1` share the first TPH table offset, continuing through table `62` and `63`.
- `DEV1_EPF0` lane-oriented registers encode multiple lanes per dword for some equalization controls, while margining control/status pairs share one offset per lane.

## Dependencies

This chunk depends on external conventions rather than local declarations:

- The include guard and file-level license/header are outside or above this slice.
- Register access helpers elsewhere must understand `reg...` offset macros and matching `_BASE_IDX` macros.
- Bitfield meaning, masks, shifts, and reset values are not defined here; those are expected in related generated headers or hardware documentation.
- Consumers must know whether these offsets are dword-based, byte-based, or otherwise transformed by AMDGPU register macros. The naming and values match the surrounding generated `asic_reg` style, but this chunk alone does not define the accessor semantics.

## Risks

- Because this is generated register ABI data, manual edits are high-risk. A wrong offset or `_BASE_IDX` can direct driver code to the wrong PCIe/NBIO register.
- Shared offsets are intentional and must not be deduplicated or treated as conflicting definitions. They represent separate fields within the same config dword.
- The chunk starts and ends inside address blocks, so reviewing only this slice can miss the full capability-chain context for `DEV0_EPF3` and `DEV1_EPF1`.
- `DEV1_EPF0` has extra capability groups not present in the visible `DEV0_EPF4` through `DEV0_EPF7` blocks. Code that assumes all EPF blocks have identical macro surfaces may fail for these endpoint/function variants.
- The uniform `_BASE_IDX` value of `5` is a dependency on the surrounding NBIO register indexing model; changing it locally would desynchronize this block from register-access infrastructure.

## Unresolved Cross-Chunk References

- `DEV0_EPF3` begins before line 9788. The address-block comment, base address, and standard header/capability macros for that endpoint-function block are in the previous chunk.
- `DEV1_EPF1` continues after line 12212. This chunk only includes its standard PCI config header through `PCIE_CAP`; its device/link/MSI/MSI-X/AER/BAR/DPA/ACS/PASID/ARI/TPH and possible later capability macros are in the next chunk.
- The related mask/shift headers for these offsets are not visible here, so field widths and bit meanings for registers such as AER status, DPA, ACS, PASID, ARI, TPH, 16GT PHY, and margining must be resolved from other generated files or AMD hardware docs.
- Call sites that use these symbols are outside this chunk. Actual semantics such as read/write ordering, reset handling, and error recovery behavior cannot be proven from this macro-only slice.
