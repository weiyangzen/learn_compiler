# Chunk Research: chunk_683ebeac0149_0004

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h`
Line range: 27146-36263

## Scope and Role

This chunk is part of an auto-generated Gaudi2 ASIC register header for the DCORE0 sync-manager object block (`DCORE0_SYNC_MNGR_OBJS`, prototype `SOB_OBJS`). The visible range contains only preprocessor register-address definitions: 4,559 `#define` entries and blank separator lines. There are no C functions, structs, enums, inline helpers, conditionals, or executable statements in this chunk.

The chunk covers monitor-object register arrays used by the sync manager. It starts in the middle of the `MON_PAY_DATA` array, contains the complete `MON_ARM` array, and ends in the middle of the `MON_CONFIG` array.

## Visible Register API Surface

- `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_DATA_1274` through `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_DATA_2047`, lines 27147-28693, map 774 monitor payload-data registers from `0x410D3E8` through `0x410DFFC`.
- `mmDCORE0_SYNC_MNGR_OBJS_MON_ARM_0` through `mmDCORE0_SYNC_MNGR_OBJS_MON_ARM_2047`, lines 28695-32789, map all 2,048 monitor arm registers from `0x410E000` through `0x410FFFC`.
- `mmDCORE0_SYNC_MNGR_OBJS_MON_CONFIG_0` through `mmDCORE0_SYNC_MNGR_OBJS_MON_CONFIG_1736`, lines 32791-36263, map the first 1,737 monitor configuration registers from `0x4110000` through `0x4111B20`.
- Every visible register advances by 4 bytes from the previous index in the same family, matching the 32-bit MMIO stride expected by call sites that compute `base + index * sizeof(u32)` or `base + mon_offset`.

## Control Flow

There is no runtime control flow in this chunk. The header contributes compile-time constants used by Gaudi2 driver code to form MMIO register addresses.

The effective control flow is in consumers outside this chunk: driver routines select a monitor id, compute a byte offset, write payload/address/configuration registers, and finally write `MON_ARM` to arm the monitor. Repository references show these macros used with `WREG32`, `FIELD_PREP`, `lower_32_bits`, and `upper_32_bits` in Gaudi2 sync-manager setup paths. This chunk itself only provides the address constants those paths rely on.

## State Model

- The hardware state represented here is an indexed monitor-object table for DCORE0.
- `MON_PAY_DATA_n` holds the payload value written when monitor `n` fires. Its bit layout is described by masks such as `DCORE0_SYNC_MNGR_OBJS_MON_PAY_DATA_DATA_MASK` in the sibling mask header.
- `MON_ARM_n` holds the arm/trigger definition for monitor `n`. The sibling mask header defines fields for `SID`, `MASK`, `SOP`, and `SOD`, which consumers combine with `FIELD_PREP`.
- `MON_CONFIG_n` holds per-monitor configuration bits. The sibling mask header defines fields including `LONG_SOB`, `CQ_EN`, `WR_NUM`, `LBW_EN`, `MSB_SID`, and `LONG_HIGH_GROUP`.
- The macro numbering implies a one-to-one relation between monitor index and same-index entries across `MON_PAY_ADDRL`, `MON_PAY_ADDRH`, `MON_PAY_DATA`, `MON_ARM`, `MON_CONFIG`, and later monitor status/security regions elsewhere in the file.

## Dependencies

- The file is guarded by `ASIC_REG_DCORE0_SYNC_MNGR_OBJS_REGS_H_` and is included indirectly through `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_regs.h`.
- Field interpretation depends on `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_masks.h`; this chunk gives addresses only, not bit positions or masks.
- Runtime access depends on the Habanalabs register I/O layer and MMIO helpers such as `WREG32`/`RREG32`, plus Linux bitfield helpers like `FIELD_PREP`/`FIELD_GET`.
- Cross-DCORE addressing depends on architectural constants such as `DCORE_OFFSET` and `CFG_BASE` in Gaudi2 driver code. These constants are not declared in this chunk, but consumers use them with DCORE0 base macros to address equivalent blocks on other DCOREs.
- Security/protection setup in Gaudi2 code uses contiguous monitor ranges. The fixed 4-byte stride and complete 2,048-entry array shape are part of that contract.

## Risks and Invariants

- This is an auto-generated register map; manual edits would risk diverging from the ASIC specification. The file prologue explicitly marks the generated region as not for editing.
- Consumers often compute addresses from `_0` plus `mon_id * 4` instead of naming every macro. Any break in contiguity, stride, or ordering would silently target the wrong hardware register.
- The chunk boundaries split register families. `MON_PAY_DATA_0` through `MON_PAY_DATA_1273` are outside this chunk, and `MON_CONFIG_1737` through `MON_CONFIG_2047` continue after it. A per-file report must merge these chunks before making whole-array claims.
- The visible `MON_CONFIG` slice is incomplete. Code that assumes all 2,048 monitor config definitions are visible from this report alone would undercount the hardware monitors by 311 entries.
- Bitfield semantics are not encoded in these macros. Using a `MON_ARM` mask with a `MON_CONFIG` address, or using a payload value as an arm value, will compile because all macros are plain integer constants.
- Register addresses are DCORE0-relative MMIO offsets. Callers that need another DCORE must add the correct DCORE offset; using DCORE0 addresses directly would configure only DCORE0.
- Monitor programming order matters in consumers even though this chunk cannot express it. Payload address/data and configuration should be set before arming a monitor; writing `MON_ARM_n` early can expose partially programmed monitor state.

## Unresolved Cross-Chunk References

- The preceding chunk contains earlier monitor payload data definitions, including `MON_PAY_DATA_0` through `MON_PAY_DATA_1273`, and likely other related monitor payload address arrays.
- The next chunk contains the rest of the `MON_CONFIG` array starting at `MON_CONFIG_1737`, followed by later sync-manager object registers.
- Whole-file array counts for monitor payload, arm, config, status, security, and SOB object registers must be validated by adjacent chunk reports because this chunk starts and ends inside generated arrays.
- The actual monitor programming flows are in Gaudi2 driver source files, especially code using `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_DATA_0`, `mmDCORE0_SYNC_MNGR_OBJS_MON_ARM_0`, and `mmDCORE0_SYNC_MNGR_OBJS_MON_CONFIG_0`; this chunk only exposes their expanded address ranges.
