# Chunk Research: chunk_3e1ec2f6dfbf_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`
Line range: 12436-14910

## Scope and Role

This chunk is a generated AMD NBIO 4.3.0 register offset header segment. It contains preprocessor constants only: no functions, structs, enums, runtime branches, or executable statements. The exported API is a set of register-name macros and matching base-index macros used by AMDGPU NBIO/PCIe/GDC code to address hardware registers.

Within the requested range there are 2,396 visible `#define` entries: 1,198 register offset macros and 1,198 matching `_BASE_IDX` macros. The range starts in the middle of the PCIe MSI-X vector table with `regPCIEMSIX_VECT173_MSG_DATA_BASE_IDX`, then continues through vectors 173-255, PCIe MSI-X pending-bit-array entries, RCC/BIF register groups, and GDC/SION register groups. It ends inside the start of the `nbio_nbif0_gdc_GDCDEC` block at `regGDC1_NGDC_RESERVED_0`, before that register's `_BASE_IDX` and later GDC/RAS offsets.

## APIs and Macro Families

The visible API convention is:

- `reg<NAME>`: numeric register offset value for an NBIO 4.3.0 hardware register.
- `reg<NAME>_BASE_IDX`: generated base-index selector used with the AMD register-access infrastructure to choose the correct register base/aperture.

Major visible groups:

- Lines 12436-13094: tail of the PCIe MSI-X table under the earlier `0x10170000` base-address marker. The chunk includes the tail of vector 173 and all vectors 174-255. Each vector repeats `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL`; all use base index 5 and monotonically advance from `0x1c2b7` through `0x1c3ff`.
- Lines 13097-13113: PCIe MSI-X PBA registers `regPCIEMSIX_PBA_0` through `regPCIEMSIX_PBA_7`, offsets `0x1c400` through `0x1c407`, also base index 5.
- Lines 13116-13141: `nbio_nbif0_rcc_shadow_reg_shadowdec`, base address `0x10130000`, defining PCI configuration shadow/SUC index-data offsets such as `regSHADOW_COMMAND`, base-address and bridge-window fields, and `regSUC_INDEX`/`regSUC_DATA`.
- Lines 13144-13151: `nbio_nbif0_bif_swus_SUMDEC`, base address `0x1013b000`, defining `regSUM_INDEX`, `regSUM_DATA`, and `regSUM_INDEX_HI`.
- Lines 13154-13587: `nbio_nbif0_rcc_strap_rcc_strap_internal`, base address `0x10100000`, defining a large `RCC_STRAP1_*` family for BIF strap registers, DEV0 port straps, and DEV0/DEV1/DEV2 EPF strap registers.
- Lines 13590-13653: `nbio_nbif0_bif_rst_bif_rst_regblk`, base address `0x10100000`, defining reset and reset-interrupt offsets: hard/self resets, VPU reset, PF FLR reset controls for PF0-PF3, D3hot-to-D0 reset controls, interrupt status/mask registers, and D-state value registers.
- Lines 13656-13840: `nbio_nbif0_bif_misc_bif_misc_regblk`, base address `0x10100000`, defining miscellaneous BIF/NBIF controls: ROM offset, BIOS strap control, scratch, interrupt line polarity/enable, VC allocation, BIFC DMA attributes, BME/error logs, timeout, broadcast, early-wakeup, and performance counter high-half offsets.
- Lines 13842-13843: `nbio_nbif0_bif_misc_pfvf_bif_misc_pfvf_regblk` is present as an empty address-block marker within this range.
- Lines 13846-13870: `nbio_nbif0_bif_ras_bif_ras_regblk`, base address `0x10100000`, defining BIFL RAS central control/status, leaf controls/statuses, IOHUB RAS interrupt control, and IOHUB virtual-wire response.
- Lines 13874-14075: RCC downstream/downstream-port/endpoint/device blocks at base address `0x10120000`, including `RCC_DWN_DEV0_2_*`, `RCC_DWNP_DEV0_2_*`, `RCC_EP_DEV0_*`, and `RCC_DEV0_*` registers for PCIe control, link/speed/LTR, DPA power allocation, PME, error control, GPUIOV/HostVM, peer regions, bus numbering, XDMA, and requester ID restoration.
- Lines 14078-14416: `nbio_nbif0_bif_bx_SYSDEC`, base address `0x10120000`, defining `BIF_BX1_*` offsets for indirect PCIE index/data access, SBIOS/BIOS/driver/firmware scratch registers, RLC/VCE/UVD interrupt controls, GFX MMIO remap CAM entries, temperature, D3F4, MSI-X vector validation, latency/reset/power controls, and save/restore/S5 memory-power registers.
- Lines 14268-14275: `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`, defining PF1 indirect PCIE index/data registers.
- Lines 14278-14415: `nbio_nbif0_bif_bx_BIFDEC1`, continuing `BIF_BX1_*` functional offsets for BIF/doorbell/HDP/translation/mailbox and PCIE controls.
- Lines 14418-14467: `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`, defining PF1 BME/atomic-error, doorbell aperture, HDP coherency flush/invalidate, GPU HDP flush status, transaction-pending, address-LUT bypass, mailbox transfer/receive buffers, mailbox interrupt/control, and VMHV mailbox offsets.
- Lines 14470-14571: `nbio_nbif0_rcc_strap_BIFDEC1:1`, base address `0x10120000`, defining `RCC_STRAP2_*` BIF, DEV0 port, and DEV0 EPF0/EPF1 strap offsets.
- Lines 14574-14739: `nbio_nbif0_gdc_dma_sion_SIONDEC`, base address `0x1400000`, defining `GDC_DMA_SION_*` scheduling/credit registers for client lanes CL0-CL3 and common control registers. All use base index 3.
- Lines 14742-14901: `nbio_nbif0_gdc_hst_sion_SIONDEC`, base address `0x1400000`, defining `GDC_HST_SION_*` scheduling/credit registers for CL0-CL2, `GDC_HST_SION_CNTL_REG0/1`, and `S2A_DOORBELL_ENTRY_0_CTRL` through `S2A_DOORBELL_ENTRY_15_CTRL` plus `S2A_DOORBELL_COMMON_CTRL_REG`. All use base index 3.
- Lines 14904-14910: start of `nbio_nbif0_gdc_GDCDEC`, base address `0x1400000`, with `regGDC1_SHUB_REGS_IF_CTL`, `regGDC1_NGDC_MGCG_CTRL`, and `regGDC1_NGDC_RESERVED_0`. The last macro's `_BASE_IDX` is outside this chunk.

## Control Flow

There is no executable control flow in this chunk. The effective generated-file flow is declarative:

1. Address-block comments identify the hardware decode block and base address.
2. Each register offset macro is immediately followed by its `_BASE_IDX` selector.
3. Repeated hardware instances are expanded as explicit macro names rather than loops or arithmetic templates.

Runtime control flow is supplied by code outside this header. For example, interrupt setup code may use MSI-X vector offsets, reset code may use `BIF_RST_*` and `DEV0_PF*_FLR_RST_CTRL` offsets, virtualization code may use PF/VF and HostVM/GPUIOV offsets, and GDC code may program SION credit/timeslot registers. This chunk only makes the numeric addresses available to those callers.

## State and Data Semantics

This header has no mutable software state. Its compile-time state is the set of preprocessor symbols it defines.

Hardware state represented by these offsets includes:

- MSI-X state for vectors 173-255: message address low/high, message data, vector control, and PBA registers.
- PCI configuration and shadow state: bridge command/window fields, SUC/SUM indirect index-data registers, and PCIE indirect index/data apertures.
- Strap state: RCC/BIF/DEV/EPF strap registers for internal and BIFDEC1 instances.
- Reset and power-transition state: hard reset, self reset, PF FLR controls, D3hot-to-D0 reset controls, reset interrupt status/masks, D-state values, save/restore controls, and S5 memory power controls.
- BIF/NBIF miscellaneous state: scratch registers, interrupt line controls, VC allocation, BIFC DMA attribute overrides, BME and RCCBIH error logs, broadcast and timeout controls, and performance counter high halves.
- RAS state: BIFL central/leaf RAS controls and status plus IOHUB RAS signaling registers.
- PCIe endpoint/downstream/root-complex state: link and speed controls, LTR message controls, DPA allocation and PME controls, error controls, bus numbering, peer-region mapping, requester ID restore, and XDMA range registers.
- Virtualization and PF/VF state: PF1 indirect access, GPUIOV/HostVM controls, doorbell apertures, HDP coherency controls, address-LUT bypass, and mailbox registers.
- GDC/SION state: DMA/HST request/read-response/write-response burst targets, timeslots, request/data/read-response/write-response pool credit allocation, SION control registers, S2A doorbell entry controls, and early GDC1 control offsets.

The offset values are generated constants, not self-describing access policies. The header does not encode reset values, read/write permissions, sticky status behavior, write-one-to-clear semantics, or sequencing requirements.

## Dependencies and Integration Points

This chunk depends only on the C preprocessor, but it is not useful alone. It must be used with:

- The file-level include guard and earlier macro context from `nbio_4_3_0_offset.h`.
- Matching field definition headers such as `nbio_4_3_0_sh_mask.h` when callers need bit positions or masks within the registers named here.
- AMDGPU register access helpers that interpret `reg...` offsets together with `reg..._BASE_IDX` values.
- The generated register-base tables for base indices 3 and 5. Most NBIO/RCC/BIF/PCIe offsets in this chunk use base index 5, while GDC/SION/GDC1 offsets use base index 3.
- Hardware/firmware documentation or nearby driver code for side effects and ordering, especially reset, interrupt, mailbox, doorbell, RAS, and power-management registers.

The address-block comments show that this chunk crosses several independently decoded hardware regions: PCIe MSI-X, RCC shadow/SUM/strap, BIF reset/misc/RAS, BIF_BX/BIFPFVF, RCC_STRAP2, GDC DMA/HST SION, and GDCDEC. Consumers must not assume one base index or base address applies to the whole range.

## Risks and Edge Cases

- The chunk starts on `regPCIEMSIX_VECT173_MSG_DATA_BASE_IDX`; the matching `regPCIEMSIX_VECT173_MSG_DATA` macro is at line 12435 in the previous chunk. Pairwise validation of offset/base-index macros must merge with the previous range.
- The chunk ends at `regGDC1_NGDC_RESERVED_0`; its `_BASE_IDX` macro appears after line 14910. Pairwise validation of the final GDC1 register must merge with the next range.
- The `nbio_nbif0_bif_misc_pfvf_bif_misc_pfvf_regblk` address block is visible but has no register definitions in this range, which could look like a missing extraction unless adjacent generated data is checked.
- Several macro families are highly regular, such as MSI-X vectors, scratch registers, strap registers, GFX MMIO CAM entries, PF mailbox DW registers, and SION client-lane credit/timeslot registers. Driver code or tooling should still use explicit generated names because gaps, duplicate offsets, and non-monotonic ordering are visible in places.
- Some distinct macros intentionally share offsets, especially in the RCC endpoint DPA allocation/control region around `0x8d6a`-`0x8d72` and the console IOV offset/stride pair at `0x8daf`. A duplicate-offset scan should not automatically treat every duplicate as an error.
- Manual edits to this generated header can silently redirect MMIO accesses to the wrong hardware aperture. The numeric offset and `_BASE_IDX` must remain synchronized.
- Reset, FLR, D3hot/D0, RAS, mailbox, doorbell, HDP flush, and SION credit registers may have hardware side effects. This offset-only header does not identify safe read/modify/write sequences.
- Most of the chunk uses base index 5, but the GDC/SION tail uses base index 3. Code that derives addresses from nearby macros must account for the base-index transition at line 14574.

## Unresolved Cross-Chunk References

- The PCIe MSI-X table begins before this chunk at the `0x10170000` base-address marker and vectors 0-173. Earlier lines are needed to document the full vector table and to pair `regPCIEMSIX_VECT173_MSG_DATA` with the visible `_BASE_IDX`.
- The current range includes PBA registers but not any later consumer-specific MSI-X policy; interrupt allocation, masking, and pending-bit semantics are outside this offset table.
- The `RCC_STRAP1_*` and `RCC_STRAP2_*` families are visible only as offsets. Field definitions, strap reset meanings, and firmware ownership are outside this chunk.
- The `BIF_BX1_*` group spans multiple visible address blocks and overlaps with PF-specific groups. Whole-file research should reconcile these with adjacent chunks and matching shift/mask headers before describing the complete BIF_BX1 register set.
- The `GDC1_NGDC_RESERVED_0` definition is split from its `_BASE_IDX`, and subsequent GDC1 and GDC RAS registers begin after this chunk.
- Runtime call sites that consume these macros, including NBIO initialization, PCIe interrupt setup, reset/FLR handling, RAS handling, virtualization/mailbox setup, HDP coherency programming, and GDC/SION configuration, are outside the requested slice.
