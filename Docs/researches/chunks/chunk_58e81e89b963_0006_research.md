# Chunk Research: chunk_58e81e89b963_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 12260-14849

## Scope

This chunk is part of a generated AMDGPU NBIF 6.3.1 register shift/mask header. It contains only C preprocessor constants: register-field `__SHIFT` values and bitfield `MASK` values. There are no functions, structs, enums, storage definitions, or executable control flow in this range.

The visible line range starts in the middle of `BIF_CFG_DEV0_EPF2_PCIE_UNCORR_ERR_MASK`, continues through later EPF2 PCIe extended capability field definitions, covers the full `BIF_CFG_DEV0_EPF3_*` PCI configuration-space field set, then defines several RCC/PFC NBIF address blocks and the beginning of a PCIe MSI-X table block up to the shift macro for vector 54 control.

## APIs And Exports

The exported API is the macro namespace itself. Driver code can include this header and use these constants to compose, extract, or test NBIF register fields with the usual AMD register helpers.

Main macro families visible here:

- `BIF_CFG_DEV0_EPF2_PCIE_*`: tail of endpoint function 2 PCIe AER uncorrectable error mask plus AER severity, correctable error status/mask, AER capability control, header/TLP prefix logs, BAR enhanced capability, power budget, DPA, ACS, PASID, and ARI capability/control field constants.
- `BIF_CFG_DEV0_EPF3_*`: endpoint function 3 PCI configuration and PCIe capability field constants, including vendor/device IDs, command/status, BARs, ROM, interrupt registers, vendor capability, PM capability/status, PCIe capability, device/link capability/control/status, MSI/MSI-X capability, vendor-specific extended capability, AER status/mask/severity/logging, BAR enhancement, power budget, DPA, ACS, PASID, and ARI.
- `RCC_DEV0_1_RCC_*`: RCC root/control block constants for VDM support, bus control, feature controls, link controls, requester ID restore, LTR switch control, multi-hop arbitration, and margining parameters.
- `RCC_EP_DEV0_1_*`: endpoint-side RCC/PCIe constants for scratch/control, interrupt enable/status, RX/TX controls, hidden-register decode gates, LTR, straps, DPA, PME, requester ID, AER/error controls, and link-speed straps.
- `RCC_DWN_DEV0_1_*` and `RCC_DWNP_DEV0_1_*`: downstream/downstream-port constants for reserved/scratch/control, config, RX, bus, hidden-register decode, strap, error, link-speed/link-control, multi-function strap, and endpoint LTR message capture fields.
- `RCC_PFC_AMDGFX_*` and `RCC_PFC_AMDGFXAZ_*`: PFC LTR, PME restore, sticky AER/header restore, and auxiliary power override constants for two function-specific PFC blocks.
- `PCIEMSIX_VECT0_*` through partial `PCIEMSIX_VECT54_*`: MSI-X table vector fields for address low/high, message data, and control mask bit.

Macro naming follows the generated convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. The `_MASK_MASK` spelling on fields such as `BIF_CFG_DEV0_EPF2_PCIE_UNCORR_ERR_MASK__MC_BLOCKED_TLP_MASK_MASK` is intentional: the register is named `...ERR_MASK` and the field is also named `..._MASK`.

## Control Flow

There is no runtime control flow. The chunk's "flow" is a declarative register map ordered by hardware block:

1. Continue EPF2 PCIe AER mask/severity and downstream PCIe extended capabilities.
2. Start the `nbif_bif_cfg_dev0_epf3_bifcfgdecp` address block and define EPF3 PCI/PCIe configuration-space fields from basic header fields through PCIe extended capabilities.
3. Define RCC port decode blocks for device 0, endpoint, downstream, downstream-port, and PFC variants.
4. Start the `nbif_pciemsix_0_usb_MSIXTDEC` address block and enumerate MSI-X table vectors sequentially.

Consumers impose any actual control flow by reading or writing registers, then applying these masks/shifts.

## State And Data Model

This range models hardware register state as bit positions and bit masks. Most registers are 16-bit or 32-bit PCI/PCIe fields represented with `L`-suffixed integer constants. The state categories visible include:

- PCIe AER state: uncorrectable/correctable status, masks, severity policy, first-error pointer, ECRC controls, header logs, TLP prefix logs, and sticky restore fields.
- PCIe capability state: device/link capabilities, link control/status, link speed/equalization, completion timeout, atomic operations, IDO, LTR, OBFF, end-to-end TLP prefix support, FRS, DRS, and ARI/PASID/ACS capabilities.
- Addressing/resource state: BAR size capability/control, ROM base/validation fields, MSI/MSI-X message address/data/mask/pending fields, requester ID restore.
- Power management state: PM capability/status/control, PME, power budget, DPA latency/substate allocation, PFC LTR and auxiliary power fields.
- RCC policy state: decode-to-hidden-register enables for Gen2 through Gen5, RX/TX error ignore/disable bits, link speed straps, VDM support, lane/link width and link configuration controls, feature disables, and margining controls.
- MSI-X table state: each vector has low address bits starting at bit 2, full high address and message data fields, and a control `MASK_BIT` at bit 0.

There is no owned mutable software state in this header; all state is external hardware or PCI configuration state interpreted by users of the macros.

## Dependencies

The chunk depends on the rest of the generated NBIF header for include guards, earlier address definitions, and adjacent field constants. It also depends semantically on AMDGPU register access helpers elsewhere in the driver tree, which normally combine register offsets from companion headers with these shift/mask constants.

Important local dependencies:

- The EPF2 block begins before line 12260. This chunk only includes the final four mask values of `BIF_CFG_DEV0_EPF2_PCIE_UNCORR_ERR_MASK`; earlier fields such as DLP, surprise down, poisoned TLP, flow control, completion timeout, and other AER mask bits are in the previous chunk.
- The EPF3 register field definitions likely pair with EPF3 register offset constants in a sibling `*_offset.h` file or earlier generated sections.
- The `addressBlock:` comments identify hardware blocks (`nbif_bif_cfg_dev0_epf3_bifcfgdecp`, `nbif_rcc_dev0_RCCPORTDEC`, `nbif_rcc_ep_dev0_RCCPORTDEC`, `nbif_rcc_dwn_dev0_RCCPORTDEC`, `nbif_rcc_dwnp_dev0_RCCPORTDEC`, `nbif_rcc_pfc_amdgfx_RCCPFCDEC`, `nbif_rcc_pfc_amdgfxaz_RCCPFCDEC`, `nbif_pciemsix_0_usb_MSIXTDEC`) but do not themselves define base addresses.
- The MSI-X vector block continues after this chunk. Line 14849 includes only `PCIEMSIX_VECT54_CONTROL__MASK_BIT__SHIFT`; its matching mask and vectors 55 onward are unresolved here.

## Risks And Edge Cases

- Because the file is generated and extremely repetitive, manual edits are high risk. A one-bit shift or mask error would silently misprogram PCIe/NBIF behavior.
- Boundary risk is present in this chunk: it starts and ends mid-register. Any merged report must not describe `BIF_CFG_DEV0_EPF2_PCIE_UNCORR_ERR_MASK` or `PCIEMSIX_VECT54_CONTROL` as fully contained in this range.
- Some masks are full-width (`0xFFFFFFFFL`) and some are narrow PCI config fields (`0xFFFFL`, `0x00FFL`, etc.). Consumers must use the proper register width and access path.
- The `L` suffix assumes the usual kernel C integer handling for these generated constants. Code that casts or shifts without matching AMDGPU helper conventions could hit signedness/width issues on unusual expressions.
- Register and field names encode similar words repeatedly, especially `MASK_MASK` and duplicated EPF2/EPF3 capability blocks. Text-based refactors or search-and-replace are easy to misapply across functions or blocks.
- MSI-X vector generation is patterned; this chunk shows vectors 0 through 53 complete and vector 54 incomplete. Tools validating vector table coverage must account for following chunks.

## Unresolved Cross-Chunk References

- Previous chunk: beginning of `BIF_CFG_DEV0_EPF2_PCIE_UNCORR_ERR_MASK` and earlier EPF2 PCIe config/capability fields.
- Previous chunk or file prologue: include guard, license, generation context, and any helper macro assumptions.
- Companion generated files: register offsets and base addresses for all field masks in this `*_sh_mask.h` header.
- Following chunk: `PCIEMSIX_VECT54_CONTROL__MASK_BIT_MASK`, vectors 55 onward, and any later address blocks or closing include guard.
