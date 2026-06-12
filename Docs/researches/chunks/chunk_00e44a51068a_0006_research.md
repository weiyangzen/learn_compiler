# Chunk Research: chunk_00e44a51068a_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 12289-15107

## Scope

This chunk is a generated AMD NBIO 7.9.0 ASIC register shift/mask header segment. It contains C preprocessor constants only: no functions, structs, enums, runtime branches, or executable statements. The range defines 2,036 `#define` macros and 771 comment lines for PCIe capability fields, RCC/NBIF control fields, PFC sticky-restore fields, and the beginning of a large MSI-X table.

The chunk starts in the middle of `BIF_CFG_DEV0_EPF1_0_PCIE_UNCORR_ERR_SEVERITY`: the `DLP_ERR_SEVERITY__SHIFT` macro is just before the range, while the rest of the severity shifts and all visible severity masks are inside this chunk. It ends in the middle of `PCIEMSIX_VECT162_CONTROL`: the visible line defines `MASK_BIT__SHIFT`, while the matching `MASK_BIT_MASK` is on the next line outside the range.

## APIs And Register Families

The exported API is the macro namespace made available to AMDGPU/NBIO register access code. Each register field normally has two macros:

- `<REGISTER>__<FIELD>__SHIFT`, the least-significant bit position for the field.
- `<REGISTER>__<FIELD>_MASK`, the bit mask for extracting or updating the field.

The first visible family covers `BIF_CFG_DEV0_EPF1_0_PCIE_*` extended PCIe configuration fields for endpoint function `DEV0_EPF1_0`. It includes Advanced Error Reporting fields, corrected/uncorrected error status and masks, header logs, TLP prefix logs, enhanced capability list fields, BAR sizing/control, power budgeting, Dynamic Power Allocation, ACS, PASID, and ARI capability/control fields.

The RCC/NBIF families begin at `aid_nbio_nbif0_rcc_dev0_RCCPORTDEC` and define fields for root-complex and endpoint/downstream PCIe behavior:

- `RCC_DEV0_1_*` root-complex controls for vendor-defined message support, PMI gating, error logging, payload/read-request sizing policy, link-down handling, PME/LTR controls, requester ID restore, memory-hub arbitration, and PCIe lane margining parameters.
- `RCC_EP_DEV0_1_*` endpoint controls for scratch/state fields, unsupported-request handling, interrupt enable/status bits, LTR and TX controls, DPA capability/substate fields, PME, requester IDs, AER header log timers, RX ignore/disable controls, and link speed straps through Gen5.
- `RCC_DWN_DEV0_1_*` and `RCC_DWNP_DEV0_1_*` downstream-port fields for reserved/scratch registers, hidden register decode, FLR extension, bus control, straps, error reporting clears, link speed straps, link bandwidth notification controls, and LTR message information from the endpoint.
- `RCC_PFC_AMDGFX_*` PFC fields for LTR latency values/scales/requirements, PME restore state, sticky AER restore status, restored TLP header/prefix logs, and auxiliary power override bits.

The final family is `aid_nbio_nbif0_pciemsix_0_usb_MSIXTDEC`, a repeated MSI-X vector-table field definition block. Within this chunk it covers complete vectors `PCIEMSIX_VECT0` through `PCIEMSIX_VECT161` and the first three field groups plus one partial control macro for vector 162. Each complete vector has the same four registers:

- `ADDR_LO`: `MSG_ADDR_LO` starts at bit 2 and uses mask `0xFFFFFFFC`.
- `ADDR_HI`: `MSG_ADDR_HI` covers the full 32-bit word.
- `MSG_DATA`: `MSG_DATA` covers the full 32-bit word.
- `CONTROL`: `MASK_BIT` is bit 0.

## Control Flow

There is no runtime control flow. The declarative pattern is:

1. A comment names the register or hardware address block.
2. One or more `__SHIFT` macros define bit positions.
3. Matching `_MASK` macros define field widths and placement.
4. Repeated register instances use the same field layout under different prefixes, especially BAR1-BAR6, DPA substate power allocations 0-7, endpoint/downstream link-speed controls, sticky TLP header restores, and MSI-X vectors.

Consumers create runtime behavior elsewhere by including this header and combining these masks/shifts with register offsets from related `*_offset.h` headers and AMDGPU register access helpers.

## State

This header has no mutable state. Its compile-time state is the set of preprocessor symbols injected into each translation unit that includes it. The encoded hardware state includes:

- PCIe AER status, mask, severity, and log field layouts for corrected and uncorrected errors.
- Capability-list field layouts shared by BAR, power-budget, DPA, ACS, PASID, and ARI capability records.
- Endpoint and downstream-port policy bits for error reporting, invalid or unsupported request handling, LTR, PME, requester ID restoration, PCIe link speed support, hidden configuration decode, and FLR behavior.
- PFC sticky-restore fields that preserve or restore selected AER status and TLP header/prefix log values.
- MSI-X message address, data, and mask-bit fields for vector entries 0-162 as far as this chunk reaches.

Many fields are full 32-bit pass-through values, for example TLP header logs, prefix logs, scratch/reserved registers, restored header words, and MSI-X high address/message data registers. Other fields are single-bit controls, while several multi-bit fields encode sizes, function numbers, latency scales, substate values, link-margining parameters, or PCIe payload/read-request sizes.

## Dependencies

This chunk depends on the surrounding generated header and AMDGPU register conventions:

- Earlier lines provide the file guard, generated metadata, previous register families, and the missing first `BIF_CFG_DEV0_EPF1_0_PCIE_UNCORR_ERR_SEVERITY__DLP_ERR_SEVERITY__SHIFT` line.
- Later lines continue the MSI-X vector table, beginning with the missing `PCIEMSIX_VECT162_CONTROL__MASK_BIT_MASK` macro.
- Register offset headers, likely neighboring NBIO `*_offset.h` files, are required to map these field masks onto actual MMIO/config-space addresses.
- AMDGPU bitfield helpers or open-coded mask/shift operations are responsible for applying these macros; this header does not define accessors.
- Hardware semantics such as reset values, write-one-to-clear behavior, side effects, and access permissions are not encoded here and must come from the hardware register database or driver call sites.

## Risks And Edge Cases

- The line range is boundary-partial at both ends. A consumer or merged report must not treat `BIF_CFG_DEV0_EPF1_0_PCIE_UNCORR_ERR_SEVERITY` or `PCIEMSIX_VECT162_CONTROL` as complete when only this chunk is considered.
- The macro naming convention creates visually awkward names such as `*_MASK_MASK` for fields whose hardware name already ends in `MASK`. This is intentional in generated AMD headers, but ad hoc parsers may misclassify these symbols.
- Some constants are 16-bit-looking masks such as `0x001FL` or `0xFFL`, while most are 32-bit-looking masks. Code should not infer register width solely from formatting.
- Several fields are security- or isolation-relevant, including ACS controls, PASID controls, requester ID restore, hidden register decode, peer-to-peer controls, invalid PASID handling, and memory target access controls. Incorrect mask/shift use can alter PCIe isolation or DMA behavior.
- MSI-X vector macros are highly repetitive. Manual edits or generator drift could introduce a single-vector inconsistency that compiles cleanly but routes interrupts incorrectly.
- Multi-bit policy fields such as payload size, read request size, DPA substate, LTR latency, and margining parameters require valid encoded values from elsewhere; these macros do not validate ranges beyond bit placement.

## Unresolved Cross-Chunk References

- The include guard, file generation provenance, and earlier NBIO register field families are outside this chunk.
- The first field shift for `BIF_CFG_DEV0_EPF1_0_PCIE_UNCORR_ERR_SEVERITY__DLP_ERR_SEVERITY` is immediately before this range, while its mask is inside this range.
- The MSI-X table continues after this chunk. At minimum, `PCIEMSIX_VECT162_CONTROL__MASK_BIT_MASK` is required to complete the vector 162 control field, and subsequent vector definitions likely follow.
- Related register offset definitions and base-index mappings are in other generated headers and are necessary to perform actual register reads/writes.
- Driver call sites that decide when these fields are read, written, cleared, or preserved are outside this generated mask header.
