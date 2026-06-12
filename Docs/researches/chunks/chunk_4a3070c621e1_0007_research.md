# Chunk Research: chunk_4a3070c621e1_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`
Line range: 14911-17355

## Scope

This chunk is a generated AMD NBIO 4.3.0 register/configuration offset header slice. It contains only C preprocessor constants and generated `addressBlock` comments. The constants expose MMIO register offsets, PCIe configuration-space offsets, and, for MMIO-style `reg*` symbols, companion `*_BASE_IDX` selector values.

The chunk starts in the middle of `nbio_nbif0_gdc_GDCDEC`: line 14911 is `regGDC1_NGDC_RESERVED_0_BASE_IDX`, while the matching `regGDC1_NGDC_RESERVED_0` offset is on line 14910 outside this range. It ends in the middle of `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` after `cfgBIF_CFG_DEV0_EPF3_1_PCIE_PWR_BUDGET_DATA`; the rest of EPF3 follows after line 17355.

## APIs and Data Surface

This file exports no functions, structs, or runtime APIs. Its public surface is macro data consumed by AMDGPU register/configuration access code after including `nbio/nbio_4_3_0_offset.h`.

Major macro families in this range:

- `regGDC1_*`: tail of GDC1/NGDC control offsets, including reserved registers, doorbell status, ATDMA/S2A miscellaneous controls, early wakeup, and power-gating master/slave controls. These are paired with `*_BASE_IDX 3` values.
- `regGDCSOC_*`: GDC RAS error response, central status, per-leaf control/status registers for leaves 0-4, and leaf 2 miscellaneous controls.
- `regSHUB_*`: SHUB reset controls for PF FLR, GFX/VPU driver reset, link reset, hard/soft reset, SDP port reset, and reset miscellaneous trailer/control.
- `regHST_CLK0_SW*_CL0_CNTL`: two SYSHUB direct clock/control offsets.
- `cfgPSWUSCFG0_1_*`: a PCIe upstream/switch configuration-space block with standard header, bridge window registers, PCIe capabilities, MSI, VC, AER, lane equalization, ACS, multicast, resizing BAR, power budget, DPA, LTR, data-link feature, 16 GT/s PHY, margining, and 32 GT/s link capability/status offsets.
- `cfgBIF_CFG_DEV0_RC1_*`: root-complex configuration-space offsets, including bridge header fields, slot capabilities/status, PCIe/AER/VC/ACS, data-link feature, 16 GT/s, lane margining, and 32 GT/s offsets.
- `cfgBIF_CFG_DEV0_EPF0_1_*`: endpoint function 0 configuration-space offsets. This is the richest endpoint block in the chunk, covering endpoint BARs, MSI/MSI-X, PCIe capabilities, AER, BAR enhanced capability, power budget, DPA, lane equalization, ACS, PASID, multicast, LTR, ARI, SR-IOV, data-link feature, 16 GT/s, margining, VF resize BARs, and 32 GT/s offsets.
- `cfgBIF_CFG_DEV0_EPF0_VF0_1_*` through `cfgBIF_CFG_DEV0_EPF0_VF15_1_*`: sixteen repeated virtual-function configuration-space blocks. Each block exposes a compact endpoint/VF header, BARs, PCIe capability, MSI/MSI-X, vendor-specific and AER offsets, TLP prefix logs, and ARI capability/control.
- `cfgBIF_CFG_DEV0_EPF1_1_*`: endpoint function 1 offsets, similar to EPF0 but ending at VF resize BAR capability/control offsets.
- `cfgBIF_CFG_DEV0_EPF2_1_*`: endpoint function 2 offsets, a smaller endpoint block ending at ARI capability/control.
- `cfgBIF_CFG_DEV0_EPF3_1_*`: beginning of endpoint function 3 offsets through the power-budget data register; this block is incomplete in the requested range.

The `cfg*` offsets are byte offsets within PCI configuration/enhanced configuration space as indicated by repeated `// base address: 0x0` comments. The `reg*` offsets are NBIO register offsets in address blocks with base address `0x1400000`, with `*_BASE_IDX` values selecting the SOC15 register base index.

## Control Flow

There is no executable control flow. Inclusion of this header only makes macro constants available to other C translation units.

The implied runtime flow is external:

1. A driver source includes this offset header, usually with the matching `nbio_4_3_0_sh_mask.h`.
2. Code selects one of these `reg*` or `cfg*` symbols for a hardware register/configuration field.
3. Register helpers such as SOC15 read/write macros, config-space accessors, or generated table code combine the offset with a base index or config-space address.
4. Optional shift/mask constants from the companion header are used to update fields safely.

## State and Hardware Meaning

The chunk models hardware-visible state addresses, not software-owned state.

The early `reg*` blocks describe control and status state for GDC/NGDC, GDC RAS, SHUB reset, and SYSHUB clock/control logic. Names imply hardware state for doorbell visibility, DMA/S2A behavior, power gating, RAS leaf aggregation, per-leaf error status, and reset domains.

Most of the chunk describes PCIe configuration-space layout for NBIO device 0 functions and virtual functions. The visible state includes standard PCI identity/command/status fields, BAR windows, bridge bus and memory windows, capability list pointers, MSI/MSI-X message state, PCIe device/link capability and status, AER status/masks/header logs/TLP prefix logs, ACS, PASID, ARI, SR-IOV VF layout and BAR state, resizable/VF-resizable BAR controls, power budget/DPA controls, multicast controls, data-link feature state, 16 GT/s and 32 GT/s link state, and per-lane equalization or margining state.

Several offsets intentionally alias because PCI capabilities encode different layouts at the same byte position depending on 32-bit versus 64-bit MSI mode. Examples visible here include `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` at `0x00a8`, plus `MSI_MASK` and `MSI_MSG_DATA_64` at `0x00ac`, with related pending/mask aliases.

## Dependencies

- The header guard and copyright/license context are outside this line range at the top of `nbio_4_3_0_offset.h`.
- Matching bitfield definitions live in `nbio/nbio_4_3_0_sh_mask.h`; this chunk only gives offsets and base indices.
- Runtime users include at least `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`, SMU 13 PPT sources, and DC resource files that include this offset header.
- `reg*` macros depend on AMD SOC15/NBIO register access infrastructure to interpret `*_BASE_IDX` values and address blocks.
- `cfg*` macros depend on PCI/PCIe configuration-space access paths or generated tables that know the device/function context represented by prefixes such as `PSWUSCFG0_1`, `DEV0_RC1`, `DEV0_EPF0_1`, and `DEV0_EPF0_VF15_1`.
- Hardware documentation or generated register metadata is required to interpret values written to multi-bit fields; this chunk only names offsets.

## Risks and Gotchas

- The requested range cuts through register blocks at both ends. Treating line 14911 as a complete `regGDC1_NGDC_RESERVED_0` pair would miss the offset on line 14910, and treating EPF3 as complete would miss all definitions after `PCIE_PWR_BUDGET_DATA`.
- `reg*` offsets and `cfg*` offsets have different address semantics. `reg*` symbols include `*_BASE_IDX` companions and SOC15 register-base selection; `cfg*` symbols are byte offsets under base address `0x0` and do not have `*_BASE_IDX`.
- Many repeated endpoint/VF blocks have near-identical names with only `EPF0`, `EPF1`, `EPF2`, `EPF3`, or `VF0`-`VF15` changing. Scripted consumers can easily select the wrong function while still producing a valid-looking offset.
- Offset aliases in MSI capability layouts are intentional. Deduplicating by numeric offset without preserving macro names can lose mode-specific meaning.
- The VF blocks are deliberately smaller than PF endpoint blocks. Missing SR-IOV, power-budget, DPA, LTR, margining, or 32 GT/s macros in VF blocks should not be assumed to be an extraction error without checking the adjacent generated metadata.
- Some prefixes identify bridge/root-complex style config headers while others identify endpoint headers. Shared names such as `LINK_STATUS`, `DEVICE_CNTL`, and `PCIE_ADV_ERR_CAP_CNTL` do not imply identical capability placement across all blocks.
- Generated `RESERVED` names and hardware reset/RAS controls may have side effects if used by runtime code. This header cannot indicate access permissions, write-one-to-clear behavior, or sequencing constraints.

## Unresolved Cross-Chunk References

- The enclosing `nbio_nbif0_gdc_GDCDEC` block begins before this chunk. The offset for `regGDC1_NGDC_RESERVED_0` is on line 14910, while only its `_BASE_IDX` is in this range.
- Any preceding GDC1 symbols before `regGDC1_NGDC_RESERVED_0_BASE_IDX` are outside this chunk and must be merged from the previous chunk for a complete GDCDEC view.
- `cfgBIF_CFG_DEV0_EPF3_1_*` continues after line 17355; later EPF3 power budget, DPA, ACS/PASID/ARI, and any remaining endpoint capability offsets are not visible here.
- Field masks, shifts, access semantics, and enum values for all named registers/configuration fields are outside this offset header slice.
- Call sites that use these specific late-chunk macros are not visible in this file. The direct includes identify consumers of the header, but exact per-macro usage requires cross-referencing the broader AMDGPU source.
