# Chunk Research: chunk_e25b240ea3e4_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`
Line range: 2468-4946

## Scope

This chunk is a generated-style AMD NBIO 2.3 register offset header segment. It exports preprocessor constants only; there are no functions, structs, enums, includes, runtime branches, or executable statements in this line range.

The visible API is a set of symbolic register-offset names used by AMDGPU/NBIO code and generated register helpers. The chunk is dominated by PCI configuration-space offset macros for SR-IOV virtual functions under `DEV0_EPF0`, followed by the beginning of PF/VF MMIO-style register blocks for VF0 and VF1.

Visible definition count in this slice:

- 2,339 total `#define` lines.
- 2,224 `cfgBIF_CFG_DEV0_EPF0_...` PCI configuration-space offset macros.
- 115 `mm...` MMIO/register-window macros, including 57 companion `_BASE_IDX` selectors.

## API Surface

The chunk exposes two macro families:

- `cfgBIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER> 0xNNNN`: PCI configuration-space offsets for a BIF config decode block. These macros do not have visible `_BASE_IDX` companions in this chunk.
- `mmBIF_BX_...` and `mmRCC_...`: MMIO/register-window offsets with companion `..._BASE_IDX` macros. These base indices select the register base aperture used by the AMD register access layer.

Visible address-block coverage:

- Lines 2468-2479: tail of `VF2` PCIe advanced capability defines from the prior `nbio_nbif0_bif_cfg_dev0_epf0_vf2_bifcfgdecp` block. Only the final AER header-log, TLP-prefix-log, ATS, and ARI capability offsets are visible here.
- Lines 2482-4803: complete repeated `nbio_nbif0_bif_cfg_dev0_epf0_vf3_bifcfgdecp` through `nbio_nbif0_bif_cfg_dev0_epf0_vf30_bifcfgdecp` blocks. Each visible VF3-VF30 block has the same 79 PCI config-space macros with VF-specific names and identical offsets.
- Lines 4806-4813: `nbio_nbif0_bif_bx_dev0_epf0_vf0_SYSPFVFDEC`; VF0 indirect MM index/data registers: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`, all with base index `0`.
- Lines 4816-4827: `nbio_nbif0_rcc_dev0_epf0_vf0_BIFPFVFDEC1`; VF0 RCC-side PF/VF registers for error logging, doorbell aperture enable, config memory size/reserved state, and IOV function identifier, all with base index `2`.
- Lines 4830-4875: `nbio_nbif0_bif_bx_dev0_epf0_vf0_BIFPFVFDEC1`; VF0 BIF-side PF/VF state including BME status, atomic error log, doorbell self-ring GPA aperture base/control, HDP coherency flush controls, GPU HDP flush request/done, BIF transaction pending, address-LUT bypass, and mailbox transmit/receive/control/interrupt registers, all with base index `2`.
- Lines 4878-4913: `nbio_nbif0_rcc_dev0_epf0_vf0_BIFDEC2`; VF0 GFX MSI-X table-like registers for vectors 0-3 and PBA, all with base index `3`.
- Lines 4916-4923: `nbio_nbif0_bif_bx_dev0_epf0_vf1_SYSPFVFDEC`; VF1 indirect MM index/data registers, mirroring the VF0 `SYSPFVFDEC` block with base index `0`.
- Lines 4926-4937: `nbio_nbif0_rcc_dev0_epf0_vf1_BIFPFVFDEC1`; VF1 RCC PF/VF registers mirroring the VF0 RCC subset with base index `2`.
- Lines 4940-4946: start of `nbio_nbif0_bif_bx_dev0_epf0_vf1_BIFPFVFDEC1`; only `BIF_BME_STATUS`, `BIF_ATOMIC_ERR_LOG`, and the unpaired offset macro for `DOORBELL_SELFRING_GPA_APER_BASE_HIGH` are visible before the chunk boundary.

## Repeated PCI Config Blocks

For each complete VF3-VF30 BIF config block, the macro set models a PCI/PCIe configuration layout for the virtual function:

- Standard PCI header identifiers and class fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, and `BIST`.
- BAR and related config registers: `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt-line/pin, and latency/grant fields.
- PCIe capability registers around offsets `0x0064`-`0x0096`: `PCIE_CAP_LIST`, `PCIE_CAP`, device capability/control/status, link capability/control/status, and the corresponding capability/control/status 2 registers.
- MSI/MSI-X capability registers around offsets `0x00a0`-`0x00c8`: message control, 32-bit and 64-bit message address/data/mask/pending views, MSI-X table, and MSI-X PBA.
- PCIe extended/vendor/error-reporting capability registers around offsets `0x0100`-`0x0194`: vendor-specific extended capability, AER uncorrectable/correctable error status/mask/severity, AER capability control, header logs, and TLP prefix logs.
- ATS and ARI extended capability registers at offsets `0x02b0`-`0x02b6` and `0x0328`-`0x032e`.

The offsets are identical across VF3 through VF30; the VF number is encoded only in the macro name. The first visible block fragment for VF2 uses the same tail offsets as the corresponding tail of the complete VF3-VF30 blocks.

## Control Flow

There is no local C control flow. The only ordering is declarative:

- Address-block comments group generated register names by NBIO decode block and virtual function.
- Within complete PCI config blocks, offsets follow the conventional PCI/PCIe layout rather than a dense numeric sequence.
- Within MMIO blocks, every register offset macro is immediately followed by its `_BASE_IDX` companion, except where this chunk ends at line 4946 before the companion for `mmBIF_BX_DEV0_EPF0_VF1_DOORBELL_SELFRING_GPA_APER_BASE_HIGH`.

Any operational flow is imposed by external consumers that pass these constants to register read/write helpers, PCI config access helpers, SR-IOV setup paths, doorbell setup, mailbox code, interrupt/MSI-X programming, or debug/error handling code.

## State Represented

This chunk describes hardware-visible state, not driver-owned memory state:

- VF PCI identity and enablement state: IDs, command/status, class code, header/BIST, BARs, ROM base, capabilities pointer, and legacy interrupt metadata for VF3-VF30.
- PCIe link/device capability state: device/link capability, control, and status registers for both original and "2" capability generations.
- Interrupt delivery state: MSI and MSI-X capability layouts for each VF config-space block, plus VF0 GFX MSI-X vector/PBA MMIO registers.
- PCIe error and diagnostics state: AER uncorrectable/correctable error status, masks, severity, capability control, header logs, and TLP prefix logs.
- PCIe virtualization/IOMMU-related capabilities: ATS capability/control and ARI capability/control entries in each VF config-space block.
- VF0/VF1 indirect register aperture state: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.
- VF0/VF1 PF/VF operational state: BME status, atomic error logging, doorbell aperture selection, HDP coherency flush controls, flush request/done state, transaction-pending state, GFX address-LUT bypass, and mailbox transmit/receive/control state.
- VF0/VF1 RCC state: RCC error logging, doorbell aperture enable, config memory sizing/reserved state, and IOV function identity.

## Dependencies

The dependencies are convention-based and external to this chunk:

- Consumers depend on the generated macro names and literal offsets matching the NBIO 2.3 register database. This header does not validate the offsets or provide typed accessors.
- Field-level programming requires companion generated mask/shift headers or PCIe specification knowledge. This chunk gives only register offsets.
- The `cfgBIF...` constants are config-space offsets. They should not be treated as the same address-space class as `mm...` register offsets.
- The `mm..._BASE_IDX` macros are semantically part of the address. VF0/VF1 MMIO consumers must preserve the base index: `SYSPFVFDEC` uses `0`, `BIFPFVFDEC1` uses `2`, and `BIFDEC2` uses `3` in the visible range.
- The address-block comments all show `base address: 0x0`; consumers still need the external AMD register-access infrastructure to interpret base indices and decode spaces.
- Default/reset values are not present here. The same macro names with `_DEFAULT` suffix appear in companion default headers outside this chunk, but they are not defined in this offset slice.

## Risks

- Chunk-boundary incompleteness: the slice begins inside the VF2 config block and ends inside the VF1 BIF PF/VF block. A per-file summary must merge adjacent chunks before claiming complete coverage for those two blocks.
- Unpaired terminal macro: line 4946 exposes `mmBIF_BX_DEV0_EPF0_VF1_DOORBELL_SELFRING_GPA_APER_BASE_HIGH` without its `_BASE_IDX` companion inside this chunk. Parsers that require register/base-index pairs need the next chunk.
- Repetition risk: VF3-VF30 blocks are structurally identical. Manual edits, generated-file diffs, or parser transformations can easily update one VF and miss the corresponding aliases for other VFs.
- Overlapping MSI aliases are intentional in the config layout: for example, `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` share offset `0x00a8`, `MSI_MASK` and `MSI_MSG_DATA_64` share `0x00ac`, and `MSI_MASK_64` and `MSI_PENDING` share `0x00b0`. Tools must not deduplicate by offset alone.
- Sparse offsets are intentional. The PCIe capability blocks skip unused/reserved regions; code generation or validation should preserve literal values rather than infer missing registers.
- Name-derived logic must distinguish `cfgBIF_CFG...` config offsets from `mmBIF_BX...` and `mmRCC...` MMIO offsets. They share VF naming but not access mechanics.
- Base-index changes are operationally significant. Normalizing or dropping `_BASE_IDX` values would redirect MMIO accesses to the wrong NBIO aperture.

## Unresolved Cross-Chunk References

- The full `nbio_nbif0_bif_cfg_dev0_epf0_vf2_bifcfgdecp` block begins before line 2468. This chunk only sees the final 12 VF2 PCIe/AER/ATS/ARI defines.
- VF1 `nbio_nbif0_bif_bx_dev0_epf0_vf1_BIFPFVFDEC1` continues after line 4946. The rest of the VF1 doorbell, HDP flush, mailbox, and related base-index definitions must be resolved in the next chunk.
- Later chunks likely continue the same PF/VF MMIO pattern for VF1 and additional VFs. This chunk cannot confirm how far that repetition extends.
- Exact call sites and programming sequences for these macros are outside this generated offset header and require cross-file research in AMDGPU NBIO, SR-IOV, mailbox, doorbell, PCI config, interrupt, and register-access code.
- Field masks, shift values, reset defaults, and side-effect semantics are outside this offset-only chunk and must be read from companion generated headers and hardware-facing driver code.
