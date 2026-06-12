# Chunk Research: chunk_8483d997a219_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`  
Line range: 66795-69224

## Scope Notes

This chunk is a generated NBIO 4.3.0 register shift/mask slice. It contains PCIe configuration bitfield macros for device 0, endpoint function 0, beginning in the middle of the physical-function `BIF_CFG_DEV0_EPF0_1_PCIE_VF_RESIZE_BAR1_CNTL` block and ending at the end of `BIF_CFG_DEV0_EPF0_VF2_1_RTR_DATA1`.

The visible range has 2,136 `#define` lines: 1,067 `__SHIFT` constants and 1,069 `_MASK` constants. It has no executable C, functions, structs, enums, include directives, or conditional preprocessor logic.

## APIs And Register Field Constants

The exported API surface is the macro namespace for NBIO PCIe config register fields. Consumers include this header with the matching NBIO offset header, then use names of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` to compose, update, or decode hardware register values.

The first visible group completes part of the physical-function VF resizable BAR and PCIe 6.0/32GT-capability area:

- Tail of `BIF_CFG_DEV0_EPF0_1_PCIE_VF_RESIZE_BAR1_CNTL`, where the `VF_BAR_SIZE` and `VF_BAR_SIZE_SUPPORTED_UPPER` shifts plus all four masks are visible; the block comment and earlier shifts are before this chunk.
- `PCIE_VF_RESIZE_BAR2_CAP/CNTL` through `PCIE_VF_RESIZE_BAR6_CAP/CNTL`, describing supported VF BAR size bits, BAR index, total BAR count, selected BAR size, and upper supported-size fields.
- `PCIE_PHY_32GT_ENH_CAP_LIST`, `LINK_CAP_32GT`, `LINK_CNTL_32GT`, and `LINK_STATUS_32GT`, describing 32 GT/s enhanced capability list metadata, equalization bypass/no-equalization support and disable bits, modified TS modes, equalization status, modified TS receipt, enhanced link behavior control, transmitter precoding status/request, and no-equalization-needed receipt.
- Received and transmitted modified TS data registers, with usage mode, information fields, vendor ID, and alternate protocol negotiation status fields.
- Per-lane `LANE_0_EQUALIZATION_CNTL_32GT` through `LANE_15_EQUALIZATION_CNTL_32GT`, each exposing downstream/upstream 32GT TX preset fields.
- Alternate protocol (`PCIE_AP_ENH_CAP_LIST`, `AP_CAP`, `AP_CNTL`, `AP_DATA1`, `AP_DATA2`, `AP_SEL_EN_MASK`) and readiness time reporting (`PCIE_RTR_ENH_CAP_LIST`, `RTR_DATA1`, `RTR_DATA2`) capability fields.

The remainder is mostly repeated SR-IOV virtual-function PCI config-space field definitions:

- Complete `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp` block for VF0, from vendor/device ID through RTR data.
- Complete `nbio_nbif0_bif_cfg_dev0_epf0_vf1_bifcfgdecp` block for VF1, with the same register families as VF0.
- Partial `nbio_nbif0_bif_cfg_dev0_epf0_vf2_bifcfgdecp` block for VF2, from vendor/device ID through `RTR_DATA1`; `RTR_DATA2` and the following VF3 block are after this chunk.

For VF0/VF1/VF2 the visible register families include standard PCI config header fields, PCIe capability/list fields, device and link capability/control/status fields, MSI and MSI-X capability fields, vendor-specific enhanced capability fields, AER uncorrectable/correctable error status/mask/severity/capability/log fields, ARI enhanced capability/control fields, and readiness time reporting fields.

## Control Flow

There is no runtime control flow in this chunk. The file is a preprocessor constant table. Any behavior comes from external AMDGPU, SMU, display, or PCIe register-access code that chooses a register address and uses these generated field constants.

The effective usage pattern is:

1. External code selects the register offset from `nbio_4_3_0_offset.h` or a generated register accessor.
2. It reads or prepares a 16-bit/32-bit PCI config register value.
3. It uses this chunk's `__SHIFT` constants to align field values and `_MASK` constants to isolate, clear, or validate fields.
4. It writes the value through the relevant NBIO/PCI config access path, or decodes a read value for status/error handling.

## State And Data Model

The represented state is hardware PCIe configuration state, not mutable C state owned by this header.

State categories visible in this range include:

- VF resource sizing state: supported VF BAR sizes, selected VF BAR index, total BAR count, and selected VF BAR size for physical-function VF resizable BAR capability registers.
- PCIe 32GT link state: enhanced capability chain metadata, equalization capability/control/status, modified TS support and received/transmitted payload fields, per-lane TX preset selection, and transmitter precoding state.
- Alternate protocol and readiness timing state: alternate protocol capability/control/data/mask fields plus reset, data-link-up, FLR, D3hot-to-D0, and validity timing fields.
- VF identity and header state: vendor ID, device ID, revision, class code, cache line, latency, header type, BIST, BARs, ROM BAR, capability pointer, interrupt line/pin, and grant/latency fields for VF0/VF1/VF2.
- VF PCIe control/status state: command/status bits, device/link capabilities, device/link controls, device/link status, PCIe capability metadata, and second-generation device/link capability/control/status fields.
- VF interrupt state: MSI and MSI-X capability-list metadata, control bits, message address/data, masks, pending bits, MSI-X table, and PBA fields.
- VF error-reporting state: AER capability-list metadata, uncorrectable error status/mask/severity fields, correctable error status/mask fields, first-error pointer, ECRC controls, multi-header logging controls, header logs, and TLP prefix logs.
- VF extended capability state: vendor-specific enhanced capability fields, ARI capability/control fields, and readiness time reporting fields.

Most VF config fields use 16-bit-style masks (`0xFFFFL`, `0x8000L`, etc.) where the underlying PCI config register is 16 bits wide or a 16-bit subfield. AER, logs, BARs, and some enhanced capability registers use 32-bit masks such as `0xFFFFFFFFL`, `0xFFF00000L`, and `0x80000000L`.

## Dependencies

This chunk depends structurally on the rest of `nbio_4_3_0_sh_mask.h` for the file license, include guard, and adjacent generated macro blocks. It also depends semantically on `nbio_4_3_0_offset.h` for register offsets; this chunk only defines bit positions and masks.

Visible local consumers of the NBIO 4.3.0 offset/mask pair include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c`

A targeted search for representative exact macro names from this chunk under AMDGPU, PM, and display implementation directories found no direct textual users outside generated ASIC register headers. The definitions may be consumed indirectly through generated register helper macros, retained for complete hardware coverage, or unused in this source snapshot. Equivalent PCIe config field patterns appear in other NBIO generation headers such as `nbio_6_1_sh_mask.h` and `nbio_2_3_sh_mask.h`.

## Risks And Edge Cases

- The requested range starts mid-block. For `BIF_CFG_DEV0_EPF0_1_PCIE_VF_RESIZE_BAR1_CNTL`, `VF_BAR_INDEX__SHIFT` and `VF_BAR_TOTAL_NUM__SHIFT` plus the block comment are before line 66795, while later shifts and all masks are in this chunk.
- The requested range ends at `BIF_CFG_DEV0_EPF0_VF2_1_RTR_DATA1__VALID_MASK`. The VF2 `RTR_DATA2` block and the next VF3 address block begin immediately after this range.
- The VF0, VF1, and VF2 blocks are highly repetitive. Copy/paste or generated-name mistakes can silently target the wrong virtual function even when the field layout is identical.
- PCIe capability fields encode both control and status. Treating status bits, error-log fields, or reserved capability-chain fields as writable configuration bits can cause incorrect behavior.
- Error-reporting fields are sensitive: AER status/mask/severity bits share similar names but have different semantics. For example, a `_STATUS`, `_MASK`, and `_SEVERITY` macro with the same error name must not be substituted for one another.
- Some macro names contain doubled semantic suffixes such as `*_ERR_MASK_MASK`; this is intentional for registers whose field name itself ends in `_MASK`. Consumers should not simplify these names by hand.
- The `L` suffix on masks leaves signedness dependent on C integer promotion in some contexts. Register helper code should use unsigned-width-safe operations, especially for masks with bit 31 set such as `0x80000000L`.
- BAR and log fields expose full-width masks. Full-width writes without preserving unrelated config-space semantics can be destructive if used outside narrow helper paths.

## Unresolved Cross-Chunk References

- The beginning of `BIF_CFG_DEV0_EPF0_1_PCIE_VF_RESIZE_BAR1_CNTL` is before line 66795, including its block comment and two initial shift definitions.
- `BIF_CFG_DEV0_EPF0_1_PCIE_VF_RESIZE_BAR_ENH_CAP_LIST` and `PCIE_VF_RESIZE_BAR1_CAP` are immediately before this chunk and provide the capability-list context for the BAR1 control tail.
- Physical-function PCIe config fields preceding the VF resizable BAR and 32GT/AP/RTR capability area are outside this range.
- VF2 continues after line 69224 with `BIF_CFG_DEV0_EPF0_VF2_1_RTR_DATA2`.
- VF3 and later virtual-function blocks begin after the VF2 continuation and are outside this chunk.
- Register offsets, accessors, reset values, hardware side effects, and PCIe specification semantics are outside this shift/mask slice.
