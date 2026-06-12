# Chunk Research: chunk_9dfaad31a6aa_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`  
Line range: 2715-6016

## Scope

This chunk is a middle slice of the generated NBIO 7.9.0 register-offset header. It contains only C preprocessor `#define` constants and generated address-block comments. The chunk starts inside the `regBIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*` macro sequence, defines the full `BIF_CFG_DEV0_EPF1_0` PCI configuration-space block, several RCC and BIF blocks, the full 256-entry MSI-X table-offset block and 8-entry PBA block, and ends inside the `bif_misc` PF/VF base-address sequence.

There are no functions, structs, enums, includes, inline helpers, loops, or runtime branches in this range. The exported surface is 3,254 macros: 1,627 register-offset macros paired one-for-one with 1,627 `_BASE_IDX` macros.

## APIs And Exports

- `regBIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*` continues from the previous chunk and covers GPU IOV graphics scheduler dwords for `GFX3SCH` tail through `GFX7SCH`, plus GPUIOV engine A/B interrupt enable and status offsets.
- `regBIF_CFG_DEV0_EPF1_0_*` belongs to `aid_nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` at base address `0x10141000`. It exports PCI config/header offsets for EPF1: vendor/device ID, command/status, BARs, ROM, capabilities, power-management, PCIe, MSI/MSI-X, vendor-specific extended capability, AER, BAR capability controls, power budget, DPA, ACS, PASID, and ARI.
- `regRCC_DEV0_1_*`, `regRCC_EP_DEV0_1_*`, `regRCC_DWN_DEV0_1_*`, and `regRCC_DWNP_DEV0_1_*` belong to RCC port decode blocks under base address `0x10131000`. They expose root-complex/common, endpoint, downstream, and downstream-port PCIe control, status, strap, DPA, requester-ID, LTR, link-speed, and error-control offsets.
- `regRCC_PFC_AMDGFX_RCC_PFC_*` belongs to `aid_nbio_nbif0_rcc_pfc_amdgfx_RCCPFCDEC` at base `0x10134000`. It exports LTR, PME restore, sticky restore, and auxiliary-power control offsets.
- `regPCIEMSIX_VECT0_*` through `regPCIEMSIX_VECT255_*` belong to `aid_nbio_nbif0_pciemsix_0_usb_MSIXTDEC` at base `0x10168000`. Each vector exports four offsets: `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL`, running contiguously from `0x1a000` through `0x1a3ff`.
- `regPCIEMSIX_PBA_0` through `regPCIEMSIX_PBA_7` belong to `aid_nbio_nbif0_pciemsix_0_usb_MSIXPDEC` at base `0x10169000`, covering pending-bit-array offsets `0x1a400` through `0x1a407`.
- `regSUM_INDEX`, `regSUM_DATA`, and `regSUM_INDEX_HI` belong to `aid_nbio_nbif0_bif_swus_SUMDEC` at base `0x1013b000`.
- `regRCC_STRAP1_RCC_*` and `regRCC_DEV[0-2]*_STRAP*` belong to `aid_nbio_nbif0_rcc_strap_rcc_strap_internal` at base `0x10100000`. They export port straps, BIF straps, and per-device/per-function strap offsets for DEV0 EPF0-EPF7, DEV1 EPF0-EPF1, and DEV2 EPF0-EPF2.
- `regHARD_RST_CTRL`, `regSELF_SOFT_RST*`, `regBIF_*RST*`, `regBIF_*INTR_*`, `regDEV0_PF*_FLR_RST_CTRL`, `regDEV0_PF*_D3HOTD0_RST_CTRL`, and D-state value macros belong to `aid_nbio_nbif0_bif_rst_bif_rst_regblk` at base `0x10100000`.
- `regREGS_ROM_OFFSET_CTRL`, `regNBIF_STRAP_BIOS_CNTL`, `regDOORBELL0_CTRL_ENTRY_0` through `_20`, and AID/VF/PF base-address macros belong to `aid_nbio_nbif0_bif_misc_bif_misc_regblk` at base `0x10100000`. The visible AID base-address sequence covers VF0-VF7 plus the beginning of PF entries.
- Every register macro has a matching `<name>_BASE_IDX` macro with value `8`, indicating the register base-index selector used by AMDGPU register access helpers.

These macros are include-time constants only. Consumers refer to them by name after including this header; there is no object-code symbol linkage.

## Control Flow

This chunk has no executable control flow. The compile-time structure is a linear stream of generated definitions:

1. Continue the EPF0 GPUIOV vendor-specific capability sequence from an earlier chunk.
2. Emit complete EPF1 PCI config-space offsets.
3. Switch through RCC control/endpoint/downstream/PFC address blocks using generated `// addressBlock:` comments.
4. Emit a large regular MSI-X table sequence, then its PBA block.
5. Emit SUM, RCC strap, BIF reset, and BIF miscellaneous blocks.
6. End mid-sequence in the PF base-address portion of `bif_misc`.

Ordering has no runtime semantics in C, but it is important for generated-header review. The vector table and AID/VF/PF address groups rely on stable contiguous numeric patterns that make generator drift visible in diffs.

## State And Data Model

The state modeled here is NBIO register address metadata, not mutable driver state. Each register contributes two preprocessor values:

- `reg...` macro: a register offset literal such as `0x10400`, `0x1a000`, or `0xcdc4`.
- `reg..._BASE_IDX` macro: the base-index selector, consistently `8` throughout this chunk.

Important data patterns visible in the chunk:

- Several PCI config-space register names intentionally share the same dword offset because they represent fields within the same PCI configuration dword. Examples include EPF1 `VENDOR_ID` and `DEVICE_ID` at `0x10400`, `COMMAND` and `STATUS` at `0x10401`, class-code fields at `0x10402`, MSI 32-bit/64-bit aliases around `0x1042a` through `0x1042d`, and DPA substate allocations packed into `0x10498` and `0x10499`.
- MSI-X table offsets are fully regular: vector `N` starts at `0x1a000 + 4*N`, with dwords ordered `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, `CONTROL`.
- MSI-X PBA offsets are contiguous at `0x1a400` through `0x1a407`.
- RCC strap offsets are sparse by design. Some strap numbers are absent from visible sequences, for example EPF strap lists often skip selected strap indices while preserving the hardware address numbering.
- BIF reset/control offsets cluster around `0xe000` through `0xe230`, separating reset controls, interrupt status, interrupt masks, PF FLR reset, PF D-state values, D3HOTD0 reset controls, and port D-state value.
- BIF miscellaneous doorbell entries run contiguously from `regDOORBELL0_CTRL_ENTRY_0` at `0xcd00` through `_20` at `0xcd14`.
- The visible VF base-address table repeats a 16-dword layout per VF from VF0 through VF7: AID0-AID3 base addresses, AID0-AID3 XCC0/XCC1 base addresses, then AID0 NBIF/ATHUB/IH/HDP base addresses. PF base-address entries begin at `0xcdc0` and continue beyond this chunk.

## Dependencies

This chunk depends on the rest of `nbio_7_9_0_offset.h` for:

- The include guard and file-level comments, which are outside this line range.
- Earlier EPF0 and GPUIOV definitions that establish the beginning of the sequence continued at line 2715.
- Later `bif_misc` PF base-address macros that complete the sequence started near the end of this chunk.
- The generated naming convention shared by the surrounding NBIO 7.9.0 offset header.

External consumers typically pair these offset macros with AMDGPU register access macros and with matching mask/shift headers in the same ASIC register tree. This chunk itself has no local include directives and no direct C dependencies beyond the preprocessor.

## Risks And Fragility

- This file is almost certainly generated from hardware register specifications. Manual edits to offsets or base-index values can silently point driver accesses at the wrong NBIO register.
- Packed PCI config dword aliases are easy to mistake for duplicate-definition errors. Shared offsets are expected for fields within the same dword and should be checked against matching mask/shift definitions before changing.
- The MSI-X vector table is highly repetitive. A one-off skipped vector, reordered dword, or incorrect offset would break interrupt table programming while remaining syntactically valid C.
- The `_BASE_IDX` value is uniformly `8` in this chunk. Any isolated change to a base-index macro would be suspicious and should be validated against the generated address-space map.
- Address-block comments do not affect compilation, but they carry the only visible grouping metadata. Moving definitions across block comments can mislead reviewers and downstream generated-report tooling.
- RCC strap sequences are sparse and not safely inferable from arithmetic alone. Missing strap numbers may be intentional hardware holes rather than omissions.
- The chunk boundaries split macro pairs/sequences: line 2715 is only the `_BASE_IDX` partner for a register macro defined at line 2714, and line 6016 defines a register whose `_BASE_IDX` partner appears at line 6017. Chunk merge logic must preserve both sides.

## Unresolved Cross-Chunk References

- The preceding chunk is needed to interpret the complete `regBIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*` block and to pair `regBIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_GFX3SCH_DW7` at line 2714 with its `_BASE_IDX` at line 2715.
- The following chunk is needed to complete the `regAID*_PF_BASE_ADDR` and related PF/XCC base-address sequence; this chunk ends at `regAID1_XCC0_PF_BASE_ADDR` without its `_BASE_IDX`.
- Matching `nbio_7_9_0_sh_mask.h` definitions are needed to understand field-level meaning for packed offsets such as EPF1 PCI config fields, DPA substate allocation dwords, RCC straps, reset controls, and interrupt status/mask registers.
- Driver usage sites are outside this generated header. The behavioral impact of any specific macro depends on AMDGPU NBIO, PCIe, SR-IOV, reset, MSI-X, and doorbell setup code that includes this file.
- This report intentionally does not update checklist or merged per-file report state.
