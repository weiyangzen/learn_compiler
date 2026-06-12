# Chunk Research: chunk_cfcefbe88d85_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 15108-17798

## Scope

This chunk is a generated AMD NBIO 7.9.0 shift/mask header slice. It contains C preprocessor constants and register-name comments only: no functions, structs, enums, executable statements, includes, or include-guard boundaries are visible in the requested range.

The range begins in the middle of the MSI-X table vector sequence: line 15108 is the `_MASK` half of `PCIEMSIX_VECT162_CONTROL__MASK_BIT`, whose register comment and shift macro are immediately before the chunk. The range then covers MSI-X vectors 163 through 255, the MSI-X PBA and SWUS SUM indirection registers, a large RCC strap section, BIF reset/status/mask controls, BIF miscellaneous doorbell and BIOS strap controls, and the beginning of a VF base-address table. The range ends at `//AID2_XCC0_VF5_BASE_ADDR` on line 17798, before that register's shift and mask constants.

Within the requested lines there are 2,083 `#define` lines: 1,041 `__SHIFT` constants and 1,042 `_MASK` constants. The count is uneven because both chunk boundaries split register groups. There are 598 visible `//` comment markers, including 5 address-block markers.

## APIs And Macro Surface

The public surface is generated register-field metadata. Names follow the local AMDGPU convention:

`<REGISTER>__<FIELD>__SHIFT`

`<REGISTER>__<FIELD>_MASK`

Consumers pair these field constants with matching register offsets from `nbio_7_9_0_offset.h` and field helper macros such as `REG_GET_FIELD`, `REG_SET_FIELD`, `REG_FIELD_SHIFT`, and `REG_FIELD_MASK`. The macros expose bit positions and masks only; they do not encode register addresses, access sizes, reset values, mutability, or write semantics.

Major visible macro families are:

- `PCIEMSIX_VECT163_*` through `PCIEMSIX_VECT255_*`, plus the trailing mask for `PCIEMSIX_VECT162_CONTROL`. Each complete vector has `ADDR_LO.MSG_ADDR_LO` at bits 31:2, `ADDR_HI.MSG_ADDR_HI` over all 32 bits, `MSG_DATA.MSG_DATA` over all 32 bits, and `CONTROL.MASK_BIT` at bit 0.
- `PCIEMSIX_PBA_0` through `PCIEMSIX_PBA_7`, each exposing a 32-bit pending-bit array dword field.
- `SUM_INDEX`, `SUM_DATA`, and `SUM_INDEX_HI`, exposing 32-bit indirect software/SWUS access fields.
- `RCC_STRAP1_RCC_DEV0_PORT_STRAP0` through `RCC_STRAP1_RCC_DEV0_PORT_STRAP14`, containing downstream/root-port strap fields for device IDs, subsystem IDs, PCIe capability enables, link width/speed, link latencies, payload support, power-budget data, ACS, VC, LTR, equalization presets, modified TS support, RTR timing, DOE, and error/logging capabilities.
- Empty comment-only placeholders for `RCC_DEV1_PORT_STRAP0` through `RCC_DEV2_PORT_STRAP14`; no shift/mask constants are present for those registers inside this chunk.
- `RCC_STRAP1_RCC_BIF_STRAP0` through `RCC_STRAP1_RCC_BIF_STRAP6`, containing global BIF straps for generation disables/kills, PX/VGA/ROM pins, SWUS/SUM access controls, error-ignore behavior, DLF, margining, PHY speed enables, link-down DMA behavior, VLINK timers, power-break controls, register protection, and Gen5/32GT enablement.
- `RCC_STRAP1_RCC_DEV0_EPF0_STRAP*` and `RCC_STRAP1_RCC_DEV0_EPF1_STRAP*`, containing endpoint-function straps for device/vendor/subsystem IDs, function enablement, revision IDs, D-state support, SR-IOV/VF capabilities, AER/ACS/ATS/PASID/MSI/MSI-X flags, BAR and doorbell aperture sizing, resize-BAR support, PME/FLR/atomic support, class code, RTR timing, and GPUIOV VSEC length.
- `HARD_RST_CTRL`, `SELF_SOFT_RST`, `SELF_SOFT_RST_2`, `BIF_GFX_DRV_VPU_RST`, `BIF_RST_MISC_CTRL*`, `DEV0_PF*_FLR_RST_CTRL`, reset interrupt status/mask registers, D3hot-D0 and power/D-state status/mask registers, PF FLR reset command bits, D-state value registers, and D3hot-D0 reset-control registers.
- `REGS_ROM_OFFSET_CTRL`, `NBIF_STRAP_BIOS_CNTL`, and `DOORBELL0_CTRL_ENTRY_0` through `DOORBELL0_CTRL_ENTRY_20`.
- Base-address registers for `VF0` through the visible start of `VF5`, split across AID-wide, XCC-specific, and block-specific names such as `AID0_VF0_BASE_ADDR`, `AID0_XCC0_VF0_BASE_ADDR`, `AID0_NBIF_VF0_BASE_ADDR`, `AID0_ATHUB_VF0_BASE_ADDR`, `AID0_IH_VF0_BASE_ADDR`, and `AID0_HDP_VF0_BASE_ADDR`.

## Control Flow

There is no runtime control flow in this header chunk. The only ordering is generated declaration order, grouped by MSI-X vector tables and NBIO address blocks.

The implied consuming flows are hardware-facing:

1. MSI-X setup code can use the vector address/data/control masks to compose or inspect vector table entries and use PBA dword masks for pending bits.
2. Indirect SWUS/SUM access code can select an index through `SUM_INDEX` and `SUM_INDEX_HI`, then read or write `SUM_DATA`.
3. PCIe strap interpretation or override paths can decode the `RCC_STRAP1_*` fields to determine device/function identity, capability presence, link capability, error handling, virtualization features, power-management features, BAR sizing, and readiness timing.
4. Reset paths can use the hard-reset, self-soft-reset, FLR, D3hot-D0, power, and D-state masks to arm resets, observe reset-related interrupts, mask those interrupts, and decode target/acknowledged D-state values.
5. Doorbell configuration code can use `DOORBELL0_CTRL_ENTRY_N` fields to assign per-entry range offset, range size, and fence enable state.
6. SR-IOV or partitioning code can use VF base-address fields to program or inspect base windows for AIDs, XCCs, NBIF, ATHUB, IH, and HDP.

Incorrect shift or mask constants would affect these flows indirectly by causing callers to read, set, clear, or interpret the wrong hardware bits.

## State Represented

This chunk creates no mutable software state. It describes hardware-visible state:

- MSI-X vector table state for vectors 163-255 and the tail of vector 162: message address, message data, and per-vector mask bit state.
- MSI-X pending-bit array state across eight 32-bit PBA registers.
- SWUS/SUM indirect access selector and data state.
- Static or latched strap state for root-port, BIF, and endpoint-function behavior. These straps describe PCIe identity, capability advertisement, link speed/width features, error behavior, power-management behavior, virtualization features, BAR sizing, and timing values.
- Reset-control and reset-status state for hard resets, self soft resets, VPU/driver mode reset, PF FLR, D3hot-D0, PME/power, link reset protection, reset grace windows, and reset interrupt masking.
- BIOS strap enable state and ROM offset state.
- Doorbell routing/range state for doorbell entries 0-20.
- VF base-address state for multiple AID/XCC/function-specific windows, with most visible base-address fields occupying bits 15:0 and `AID0_XCC0_VF*` using a 17-bit mask (`0x0001FFFFL`).

## Dependencies

- The matching register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`; this chunk does not define addresses.
- Direct in-tree includes of this sh/mask header are visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` and `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c`, both alongside the matching offset header.
- Field extraction and composition depend on AMDGPU token-pasting/register helper conventions that expect exact `__SHIFT` and `_MASK` suffix spelling.
- Register access depends on callers choosing the correct AMDGPU access path for the NBIO register space, PCIe config space, indirect SUM/SWUS access, or SOC15 register access. This header does not select an access method.
- Hardware semantics depend on AMD's NBIO 7.9.0 register database and PCI/PCIe concepts such as MSI-X, FLR, D-states, PME, SR-IOV, ATS, PASID, ACS, RTR, DLF, lane/link capability, and BAR aperture sizing.
- Similar generated headers for other NBIO versions are useful comparison points but are not interchangeable with this ASIC-version contract.

## Risks And Invariants

- Generated-map fidelity is the main invariant. Every shift must align with its corresponding mask and with the companion offset-header register name for NBIO 7.9.0.
- The chunk boundaries split two register groups. A whole-file report must merge the preceding `PCIEMSIX_VECT162_CONTROL__MASK_BIT__SHIFT` line and the following `AID2_XCC0_VF5_BASE_ADDR` shift/mask lines.
- The MSI-X vector table is highly repetitive. Off-by-one vector names or mismatched address/data/control suffixes can compile but target the wrong vector entry.
- Strap fields are dense hardware policy bits. The presence of a generated mask does not imply software may safely write the field; many straps may be fuse-, ROM-, BIOS-, or hardware-owned.
- Reset and interrupt status/mask names are intentionally parallel. Confusing `_STS`, `_MASK`, reset command, D-state value, or reset-control registers can change whether software observes, masks, requests, or configures a reset.
- Some field names themselves contain `MASK`, producing macro names like `...__DEV0_PF0_FLR_INTR_MASK_MASK`. This is expected generated naming, but string-based parsers can misclassify these as duplicate suffixes.
- Several comment-only `RCC_DEV1_PORT_STRAP*` and `RCC_DEV2_PORT_STRAP*` markers have no defines in this chunk. Consumers should not infer register absence or presence solely from these comments without checking adjacent generated data and the offset header.
- Base-address mask widths are not uniform. Most visible fields use `0x0000FFFFL`, while `AID0_XCC0_VF*` uses `0x0001FFFFL`; code that assumes a uniform 16-bit field would mishandle those entries.

## Unresolved Cross-Chunk References

- Lines before 15108 are required to complete `PCIEMSIX_VECT162_CONTROL` and the preceding MSI-X vectors/address-block context.
- Lines after 17798 are required to complete `AID2_XCC0_VF5_BASE_ADDR` and continue the VF5 base-address table for the remaining AID/XCC/NBIF/ATHUB/IH/HDP entries and later VFs.
- Register offsets, address-space selection, and block base addresses are unresolved here and must be read from `nbio_7_9_0_offset.h` and call sites.
- Runtime users of most individual fields are outside this chunk. This report identifies the generated field contract but cannot determine which fields are actively programmed on supported hardware.
- Reset values, access permissions, reserved-bit requirements, write-one-to-clear behavior, sticky behavior, fuse/strap ownership, and hardware side effects are not encoded in this shift/mask fragment and require driver usage or hardware documentation.
