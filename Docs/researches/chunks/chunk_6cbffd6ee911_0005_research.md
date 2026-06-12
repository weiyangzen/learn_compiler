# Chunk Research: chunk_6cbffd6ee911_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`
Line range: 10005-12435

## Scope

This chunk is a generated AMD NBIO 4.3.0 register-offset header slice. It contains only preprocessor `#define` constants for register offsets and matching `_BASE_IDX` constants; it defines no functions, structs, or executable code.

The range starts at the tail of the previous `BIF_CFG_DEV0_EPF0_VF15` PCIe capability block, then covers complete endpoint-function config-space blocks for `DEV0_EPF1`, `DEV0_EPF2`, and `DEV0_EPF3`, several RCC port decoder register blocks at base `0x10131000`, and the beginning of a PCIe MSI-X vector table at base `0x10170000`. The range ends mid-entry in `regPCIEMSIX_VECT173_*`.

## APIs And Data Defined

- The exported API surface is a set of C preprocessor symbols consumed by AMDGPU register access code and generated field-mask headers.
- Every visible register offset has a companion `_BASE_IDX` macro set to `5`, indicating that consumers should use register-base index 5 for address calculation.
- The chunk contains 2,400 `#define` lines: 1,200 offset macros and 1,200 `_BASE_IDX` macros.
- The visible offset macro groups are:
  - `regBIF_CFG_DEV0_EPF0_VF15_*` tail entries: 20 offsets for vendor-specific, AER, TLP prefix log, and ARI capability registers.
  - `regBIF_CFG_DEV0_EPF1_*`: 187 offsets from `VENDOR_ID` at `0x10400` through `PCIE_VF_RESIZE_BAR6_CNTL` at `0x1053c`.
  - `regBIF_CFG_DEV0_EPF2_*`: 122 offsets from `VENDOR_ID` at `0x10800` through `PCIE_ARI_CNTL` at `0x108cb`.
  - `regBIF_CFG_DEV0_EPF3_*`: 122 offsets from `VENDOR_ID` at `0x10c00` through `PCIE_ARI_CNTL` at `0x10ccb`.
  - `regRCC_DEV0_1_*`, `regRCC_EP_DEV0_1_*`, `regRCC_DWN_DEV0_1_*`, and `regRCC_DWNP_DEV0_1_*`: 54 RCC and endpoint/downstream decoder offsets, mostly in the `0xc440..0xc47a` range.
  - `regPCIEMSIX_VECT*_*`: MSI-X table offsets for complete vectors 0 through 172, plus the first three offset macros of vector 173.

## Register Blocks

- `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, base address `0x10141000`, starts at line 10048. It models a PCI endpoint function config space: standard PCI header fields, BARs, power-management capability, PCIe capability, MSI/MSI-X, vendor-specific capability, AER, BAR enhanced capability, power budget, DPA, secondary PCIe capability, lane equalization controls, ACS, PASID, multicast, LTR, ARI, SR-IOV, and VF resize BAR capabilities.
- `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`, base address `0x10142000`, starts at line 10426. It mirrors the same basic PCI/PCIe/MSI/MSI-X/AER/BAR/DPA/ACS/PASID/ARI pattern, but the visible generated block is smaller than EPF1 and ends at ARI.
- `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, base address `0x10143000`, starts at line 10674. It follows the EPF2 pattern and ends at ARI.
- `nbio_nbif0_rcc_dev0_RCCPORTDEC`, `nbio_nbif0_rcc_ep_dev0_RCCPORTDEC`, `nbio_nbif0_rcc_dwn_dev0_RCCPORTDEC`, and `nbio_nbif0_rcc_dwnp_dev0_RCCPORTDEC` all use base address `0x10131000`. They expose root/endpoint/downstream PCIe control, strap, requester ID, LTR, DPA, error, RX/TX, link-speed, and margining-related registers.
- The MSI-X table has only a base-address comment, `0x10170000`, in this chunk. Each complete vector uses four consecutive dword-style offsets: `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL`.

## Control Flow

There is no runtime control flow in this source range. Control flow appears only in consumers that include this header and select a macro for MMIO/config-space reads or writes.

The implicit access flow is data-driven:

1. Driver code selects a symbolic register macro, for example an EPF config register, RCC control register, or MSI-X vector field.
2. Register access helpers combine the offset macro with the corresponding `_BASE_IDX` value.
3. Companion field-mask/shift definitions outside this offset header are normally used to isolate or update bitfields inside the selected register.

## State And Data Effects

- The chunk itself has no storage and mutates no state.
- These macros name hardware state locations. Reads and writes through consumers can affect PCIe endpoint configuration, SR-IOV state, interrupt message routing, AER reporting, link control, DPA/power management, and RCC port behavior.
- Several symbols intentionally alias the same offset because they name different bitfields within one PCI config dword. Examples include `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, `LINK_CNTL`/`LINK_STATUS`, MSI 32-bit/64-bit variants, and capability `CAP`/`CNTL` fields.
- MSI-X vector entries are positional state. Vector `N` is laid out as four consecutive offsets starting at `0x1c000 + 4*N`; incorrect vector arithmetic would target the wrong interrupt address, data, or mask/control field.

## Dependencies

- This file is an offset companion to AMDGPU ASIC register headers. It is useful only when included by driver code that knows the NBIO 4.3.0 register-base table and the access helpers used for base index 5.
- Field-level semantics are not in this chunk. They are expected to come from sibling generated headers, commonly named with `_sh_mask.h` patterns, or from PCI/PCIe architectural definitions.
- The endpoint config-space blocks depend on PCI/PCIe conventions for standard header registers, capability list layout, AER, MSI, MSI-X, ACS, PASID, ARI, SR-IOV, and resize BAR capabilities.
- The RCC blocks depend on NBIO/RCC-specific hardware behavior not described by the macro names alone.

## Risks And Invariants

- Chunk boundaries are not semantic boundaries. Line 10005 is a `_BASE_IDX` macro for a `BIF_CFG_DEV0_EPF0_VF15` register whose offset macro appears before this range, and line 12435 is `regPCIEMSIX_VECT173_MSG_DATA` without its `_BASE_IDX` or `CONTROL` companion in this chunk.
- The `_BASE_IDX` value is uniformly `5`; changing it for any symbol would redirect accesses to a different register aperture.
- Duplicate offsets are expected for split fields. Deduplicating them mechanically would remove meaningful symbolic names used by callers.
- The EPF1/EPF2/EPF3 blocks are patterned but not identical. Copying EPF1 assumptions to EPF2 or EPF3 would overstate capabilities that are not present in their generated blocks.
- MSI-X vector offsets must remain contiguous and correctly numbered. The table is large and repetitive, so off-by-one generation or manual editing errors could silently reroute interrupts.
- Since this appears generated, manual edits should be treated as high risk unless the generator, register database, and downstream field-mask headers are updated together.

## Unresolved Cross-Chunk References

- The start of the `BIF_CFG_DEV0_EPF0_VF15` block and the offset macro paired with line 10005 are before this chunk.
- The remainder of the MSI-X table, beginning with the `_BASE_IDX` for `regPCIEMSIX_VECT173_MSG_DATA` and the `regPCIEMSIX_VECT173_CONTROL` entry, continues after this chunk.
- Consumers that read/write these macros are outside this chunk; no direct call sites are visible here.
- Bitfield masks, shifts, reset values, access permissions, and side-effect semantics are outside this offset-only header range.
- The generator or source register database that produced these constants is not visible in this chunk.
