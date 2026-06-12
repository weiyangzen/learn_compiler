# Chunk Research: chunk_d36b59bc96bc_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`
Line range: 9171-10004

## Scope

This chunk is the final slice of the generated NBIO 7.9.0 register-offset header. It starts inside the `aid_nbio_nbif0_rcc_dev0_epf0_vf0_BIFDEC2` block, at the `BASE_IDX` macro for `regRCC_DEV0_EPF0_VF0_GFXMSIX_VECT0_ADDR_LO`, and ends with the file's closing `#endif` for `_nbio_7_9_0_OFFSET_HEADER`.

The range is C preprocessor data only. It defines register offset macros and companion `*_BASE_IDX` segment selector macros for NBIO/NBIF virtual-function register blocks. There are no structs, functions, enums, inline helpers, or executable statements.

Visible register coverage includes the tail of VF0 RCC GFX MSI-X registers, then complete repeated blocks for VF1 through VF7:

- BIF PF/VF decode registers for BME status, atomic error logging, doorbell self-ring GPA aperture, HDP coherency flush/invalidate controls, GPU HDP flush request/done, transaction pending, optional graphics address LUT bypass, and PF/VF mailbox buffers.
- System PF/VF decode registers `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.
- RCC PF/VF decode registers for RCC error logging, doorbell aperture enable, configured memory size, reserved configuration, and IOV function identifier.
- RCC BIFDEC2 GFX MSI-X table registers for vectors 0-3 and the pending-bit array.

The chunk contains 719 `#define` lines: 359 offset-style macros and 360 `*_BASE_IDX` macros. The one-extra base-index macro is expected because the requested line range begins at line 9171, while the matching VF0 `regRCC_DEV0_EPF0_VF0_GFXMSIX_VECT0_ADDR_LO` offset macro is on line 9170 outside this chunk.

## APIs And Data Defined

The macro API surface follows the generated AMD register naming convention:

- `regBIF_BX_DEV0_EPF0_VF<n>_<REGISTER>` gives the register offset for BIF/NBIF PF/VF and system decode registers.
- `regRCC_DEV0_EPF0_VF<n>_<REGISTER>` gives the register offset for RCC PF/VF and GFX MSI-X registers.
- `reg..._BASE_IDX` gives the base-address segment selector to combine with the offset through SOC15/NBIO register access helpers.

The repeated VF1-VF7 BIF PF/VF decode shape is:

- Status/error and aperture registers: `BIF_BME_STATUS` at `0x00eb`, `BIF_ATOMIC_ERR_LOG` at `0x00ec`, `DOORBELL_SELFRING_GPA_APER_BASE_HIGH/LOW` at `0x00f3/0x00f4`, and `DOORBELL_SELFRING_GPA_APER_CNTL` at `0x00f5`.
- HDP coherency controls: `HDP_REG_COHERENCY_FLUSH_CNTL` at `0x00f6`, `HDP_MEM_COHERENCY_FLUSH_CNTL` at `0x00f7`, flush-only at `0x00f9`, invalidate-only at `0x00fa`, `GPU_HDP_FLUSH_REQ` at `0x0106`, and `GPU_HDP_FLUSH_DONE` at `0x0107`.
- Transaction and address mapping state: `BIF_TRANS_PENDING` at `0x0108` and `NBIF_GFX_ADDR_LUT_BYPASS` at `0x0112`.
- Mailbox registers: transmit dwords `0x0136`-`0x0139`, receive dwords `0x013a`-`0x013d`, `MAILBOX_CONTROL` at `0x013e`, `MAILBOX_INT_CNTL` at `0x013f`, and `BIF_VMHV_MAILBOX` at `0x0140`.

The repeated VF1-VF7 system decode shape is `MM_INDEX` at `0x0000`, `MM_DATA` at `0x0001`, and `MM_INDEX_HI` at `0x0006`.

The repeated VF1-VF7 RCC PF/VF shape is `RCC_ERR_LOG` at `0x0085`, `RCC_DOORBELL_APER_EN` at `0x00c0`, `RCC_CONFIG_MEMSIZE` at `0x00c3`, `RCC_CONFIG_RESERVED` at `0x00c4`, and `RCC_IOV_FUNC_IDENTIFIER` at `0x00c5`.

The repeated RCC GFX MSI-X BIFDEC2 shape, visible for the tail of VF0 and complete for VF1-VF7, is four vectors with `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` at `0x0400`-`0x040f`, plus `GFXMSIX_PBA` at `0x0800`.

Base-index values are part of the API contract:

- BIF PF/VF decode and RCC PF/VF decode registers use base index `2`.
- System decode `MM_INDEX`/`MM_DATA`/`MM_INDEX_HI` registers use base index `0`.
- RCC GFX MSI-X registers in this NBIO 7.9.0 header use base index `4`.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by other C files.

The indirect consuming flow is:

1. A driver source includes `nbio/nbio_7_9_0_offset.h` and usually the paired `nbio/nbio_7_9_0_sh_mask.h`.
2. Register access macros such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_EXT`, `WREG32_SOC15_OFFSET`, and `SOC15_REG_OFFSET` paste or pass a symbolic register macro.
3. The SOC15 register-address layer combines the register offset with its generated base-index value and the selected NBIO instance.
4. The resulting address is used for NBIO MMIO reads/writes, interrupt setup, doorbell setup, HDP flush remapping, or SR-IOV virtual-function register access.

This chunk affects control flow only indirectly: an incorrect offset or base index can make later register access read or write the wrong NBIO register, which can alter VF mailbox handling, HDP coherency flushing, doorbell programming, MSI-X delivery, memory-size reporting, or error handling.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state locations.

State represented by the visible macros includes:

- Per-VF PCIe/NBIO status and error state through BME status, atomic error log, transaction-pending, and RCC error log registers.
- Doorbell and self-ring aperture state through BIF and RCC doorbell aperture registers.
- HDP coherency state through register/memory flush and invalidate controls, including request/done handshakes.
- PF/VF mailbox state through transmit/receive message buffers and interrupt/control registers.
- Indexed MMIO access state through `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.
- GFX MSI-X state through vector address/data/control entries and the pending-bit array.

Consumers in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` use this generated header for NBIO 7.9.0 register programming. One visible direct use of the PF/VF register family is `nbio_v7_9_set_reg_remap()`, which derives the remapped MMIO offset from `regBIF_BX_DEV0_EPF0_VF0_HDP_MEM_COHERENCY_FLUSH_CNTL` when running as SR-IOV VF or with larger page sizes. The RAS manager source also includes this header but the visible RAS functions in that file mostly register interrupt IDs rather than directly touching this chunk's VF macros.

## Dependencies

- Direct source consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` and `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c`.
- The paired bitfield header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`; it defines masks and shifts for fields inside many registers whose offsets are declared here.
- Register access depends on AMDGPU SOC15 helpers and NBIO IP plumbing, including `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_EXT`, `WREG32_SOC15_OFFSET`, and `SOC15_REG_OFFSET`.
- Absolute addresses depend on generated NBIO base-address tables selected by the `*_BASE_IDX` values. This header only exposes offsets and segment indexes, not the segment base values.
- Interrupt source IDs used by nearby NBIO code come from `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/nbio/irqsrcs_nbif_7_4.h`.
- Related generated NBIF headers, such as `include/asic_reg/nbif/nbif_6_3_1_offset.h`, contain similar VF register layouts but may differ in base-index values. They should not be treated as interchangeable with this NBIO 7.9.0 map.

## Risks And Invariants

- The primary invariant is exact generated hardware-map fidelity. Numeric offsets and base indexes must match the ASIC register database.
- Offset/base-index pairs must remain paired. This chunk begins with `regRCC_DEV0_EPF0_VF0_GFXMSIX_VECT0_ADDR_LO_BASE_IDX`, whose offset macro is immediately before the chunk at line 9170. A chunk-local pairing check must account for that boundary.
- VF1-VF7 blocks are intentionally repetitive. Copy/paste or regeneration errors that mix a `VF<n>` prefix with a different VF block would compile but target the wrong virtual-function register.
- The same offsets repeat across VFs by design because each block is selected by naming and base-address routing, not by unique per-VF literal offsets in this header.
- Base index `4` for NBIO 7.9.0 GFX MSI-X registers is notable. Similar NBIF headers may use different values, so cross-family comparisons must not automatically normalize it.
- The file closes at line 10004. Removing or moving the closing `#endif` would break the include guard for the entire generated header, not just this chunk.
- These macros are token-pasting API names as well as data. Renaming, changing prefix order, or changing suffixes can break consumers even if the numeric values remain unchanged.
- Field-level semantics cannot be inferred from the offset header alone. Correct writes also require matching masks, shifts, reset values, and hardware sequencing from the paired mask header and driver code.

## Unresolved Cross-Chunk References

- The offset macro paired with the first line of this chunk, `regRCC_DEV0_EPF0_VF0_GFXMSIX_VECT0_ADDR_LO`, is on line 9170 in the previous chunk.
- The opening license and include guard for `_nbio_7_9_0_OFFSET_HEADER` are at the start of the file, outside this chunk; this chunk only contains the final `#endif`.
- Full VF0 BIF/RCC context is in previous chunks. This chunk includes only the tail of VF0 GFX MSI-X data.
- Consumers that access VF1-VF7-specific macros directly were not visible in the immediate NBIO 7.9.0 source snippets checked; many of these definitions may be generated for completeness, firmware-facing flows, SR-IOV paths, or out-of-tree/conditional users.
- The paired `nbio_7_9_0_sh_mask.h` file is required to understand bitfields for these registers.
- Absolute register addresses cannot be resolved without the SOC15/NBIO base-address data selected by base indexes `0`, `2`, and `4`.
- The generator or authoritative ASIC register database is not present in this chunk, so the hardware reason for gaps such as the missing `0x00f8` in the HDP sequence remains external.
