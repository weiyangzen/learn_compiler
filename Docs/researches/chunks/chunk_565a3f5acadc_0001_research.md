# Chunk Research: chunk_565a3f5acadc_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`
Line range: 1-2671

## Scope

This chunk is the opening slice of the generated AMD NBIO 4.3.0 register-offset header. It contains the AMD MIT-style license, opens the `_nbio_4_3_0_OFFSET_HEADER` include guard, and defines register/config-space address constants for NBIO, BIF, RCC, GDC, PF, and VF register blocks.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, executable statements, or runtime branches. The chunk defines `reg*` MMIO-style offsets with matching `*_BASE_IDX` selectors, then begins a `cfg*` PCIe configuration-space block that uses full 64-bit-looking absolute constants and does not use `*_BASE_IDX` companions.

Visible address-block coverage includes:

- `nbio_nbif0_bif_bx_SYSDEC`: PCIe indirect index/data registers, BIOS/SBIOS/driver/FW scratch registers, BIF interrupt controls, GFX MMIOREG CAM entries, and scratch ranges.
- Downstream, downstream-port, endpoint, PF, and BIF decode blocks: `RCC_DWN`, `RCC_DWNP`, `RCC_EP`, `BIF_BX_PF0`, `BIF_BX0`, and `RCC_DEV0_0` control/status registers.
- MSI-X and strap blocks: PF `RCC_DEV0_EPF0_GFXMSIX_*`, `RCC_STRAP0_*`, and repeated VF `GFXMSIX_*` definitions.
- GDC block: SHUB interface and NBIF/GDC miscellaneous controls.
- VF0 through VF15 repeated register maps for BIF PF/VF decode, system PF/VF decode, RCC PF/VF decode, and BIFDEC2 MSI-X vectors.
- The start of `nbio_pcie0_pswuscfg0_cfgdecp`, ending at `cfgPSWUSCFG0_0_PCIE_MC_RCV0`.

## APIs And Data Defined

- The public API is macro constants consumed by AMDGPU code and generated register-table macros.
- `reg<NAME>` constants provide per-register offsets, for example `regBIF_BX0_PCIE_INDEX 0x000c`, `regBIF_BX0_BIF_DOORBELL_CNTL 0x00fd`, `regBIF_BX_DEV0_EPF0_VF0_MAILBOX_CONTROL 0x013e`, and `regRCC_DEV0_EPF0_VF15_GFXMSIX_PBA 0x0800`.
- `reg<NAME>_BASE_IDX` constants select the hardware base segment for the corresponding offset. In this line range the visible base-index distribution is `0`: 57 macros, `1`: 90 macros, `2`: 677 macros, and `3`: 289 macros.
- `cfgPSWUSCFG0_0_*` constants define PCIe configuration-space addresses starting at base address `0xfffe00000000`, such as vendor/device IDs, command/status, PCIe capability registers, MSI fields, VC, AER, secondary PCIe capability, ACS, multicast, and lane equalization fields.
- The chunk has 2,339 `#define` lines. Excluding the include guard macro, it exposes 1,113 `reg*` offset macros, 1,113 matching `reg*_BASE_IDX` macros, and 112 `cfg*` address macros.
- Some different names intentionally share offsets. Examples visible in this chunk include DPA substate allocations packed into the same endpoint offsets, `RCC_CONSOLE_IOV_FIRST_VF_OFFSET` and `RCC_CONSOLE_IOV_VF_STRIDE` sharing `0x008f`, and `cfgPSWUSCFG0_0_MSI_MSG_ADDR_HI` sharing `0xfffe000000a8` with `cfgPSWUSCFG0_0_MSI_MSG_DATA`.

## Control Flow

There is no runtime control flow in this chunk. Its effect is indirect through compile-time macro expansion.

Typical consumer flow is:

1. A source file includes `nbio_4_3_0_offset.h` and the matching `nbio_4_3_0_sh_mask.h`.
2. Register helper macros paste or reference a symbolic register name.
3. For `reg*` macros, helpers combine the offset with the matching `*_BASE_IDX` value and the ASIC base-address table.
4. For `cfg*` macros, consumers use the already expanded configuration-space address constant directly or through config-space access helpers.
5. MMIO/config-space read, write, or update helpers perform the actual hardware access.

Any control-flow consequence comes from consumers using these constants to program hardware. A wrong offset or base index can route later reads/writes to the wrong NBIO, PCIe, doorbell, interrupt, virtualization, MSI-X, or config-space register.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware address state for NBIO/BIF/RCC/GDC and PCIe config blocks.
- State affected by consumers includes PCIe index/data windows, BIOS/SBIOS/driver/FW scratch registers, BIF/RCC interrupt controls, MMIO CAM remapping, doorbell aperture controls, HDP coherency flush/invalidate controls, transaction-pending status, BIF ring-buffer registers, GPU IOV configuration, host/peer bus-number and framebuffer-offset registers, endpoint link/LTR/DPA/PME controls, strap-derived configuration, VF mailbox registers, MSI-X vector tables/PBA, and PCIe standard/enhanced capability state.
- The per-VF blocks expose the same logical register shapes for VF0 through VF15. Consumers may iterate or select a VF-specific macro family at compile time rather than deriving a VF stride dynamically from this header.
- The `cfgPSWUSCFG0_0_*` constants encode byte-granular PCIe config-space addresses, unlike the earlier word-like `reg*` offsets. Mixing these two address styles would be a high-impact bug.

## Dependencies

- Direct includes found in this tree are `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c` and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`.
- Both SMU files include the matching field header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`, which supplies masks and shifts for many registers whose offsets are defined here.
- Runtime address construction depends on AMDGPU/SOC15 register helpers and the generated ASIC base-address tables. This header supplies offsets and base indexes, not the base-address table itself.
- Similar generated NBIF/NBIO headers, such as `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`, contain related names and repeated layouts; those are useful for comparison but are not substitutes for this ASIC-specific contract.
- Field-level meaning and legal bit values are outside this offset chunk and must be resolved through the matching `*_sh_mask.h` file, PCIe specifications, or hardware register documentation.

## Risks And Invariants

- Exact generated-register-map fidelity is the primary invariant. A single numeric change can silently redirect low-level hardware accesses.
- Every visible `reg*` offset in this chunk has a visible matching `reg*_BASE_IDX`; consumers generally rely on this pairing. The `cfg*` constants intentionally do not have `*_BASE_IDX` pairs.
- The same numeric offset can be valid in multiple address blocks because the base index or block context differs. Duplicate-value checks must account for block-local decode and intentional aliases.
- VF0 through VF15 blocks are highly repetitive. Copy/paste or regeneration errors that change only a VF number, offset, base index, or macro prefix may compile but target the wrong virtual function.
- Base index `0`, `1`, `2`, and `3` are all present. Treating all NBIO offsets as one base segment would break SYSDEC, BIFDEC, PF/VF, and MSI-X register access.
- PCIe config-space constants in `cfgPSWUSCFG0_0_*` are byte addresses rooted at `0xfffe00000000`; they should not be fed into helpers expecting `reg*` offsets plus base indexes.
- The include guard opens in this chunk but closes much later in the file. This line range is not a standalone valid header by itself.
- Because this is generated code, local formatting and naming conventions are part of the API. Token-pasting users can break if prefixes, instance names, VF numbers, or `_BASE_IDX` suffixes change.

## Unresolved Cross-Chunk References

- The `nbio_pcie0_pswuscfg0_cfgdecp` block continues after line 2671 with `cfgPSWUSCFG0_0_PCIE_MC_RCV1`, multicast block registers, LTR/ARI/DLF/16GT capability registers, and later PCIe config fields.
- The rest of `nbio_4_3_0_offset.h` after this chunk contains additional NBIO/PCIe blocks and the closing `#endif` for `_nbio_4_3_0_OFFSET_HEADER`.
- The matching `nbio_4_3_0_sh_mask.h` file is outside this requested range, so bitfield semantics, reset values, and legal update masks cannot be verified from this chunk alone.
- Absolute `reg*` MMIO addresses cannot be resolved without the generated base-address tables and the SOC15/AMDGPU register-address helpers used by consumers.
- The authoritative generator or register database for this ASIC map is not present in the chunk, so the reasons for gaps, aliases, address-block ordering, and base-index choices remain external.
