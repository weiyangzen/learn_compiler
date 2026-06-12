# Chunk Research: chunk_472cc99581fc_0005

Source: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h`  
Line range: 36264-43543

## Scope

This chunk is the final slice of the auto-generated Gaudi2 `DCORE0_SYNC_MNGR_OBJS` register-address header. The file identifies the block as prototype `SOB_OBJS`; this range contains only preprocessor address macros and the closing header guard.

The visible register families are:

- `mmDCORE0_SYNC_MNGR_OBJS_MON_CONFIG_1737` through `_2047`, addresses `0x4111B24` through `0x4111FFC`, 311 registers.
- `mmDCORE0_SYNC_MNGR_OBJS_MON_STATUS_0` through `_2047`, addresses `0x4112000` through `0x4113FFC`, 2048 registers.
- `mmDCORE0_SYNC_MNGR_OBJS_SM_SEC_0` through `_639`, addresses `0x4114000` through `0x41149FC`, 640 registers.
- `mmDCORE0_SYNC_MNGR_OBJS_SM_PRIV_0` through `_639`, addresses `0x4115000` through `0x41159FC`, 640 registers.

Every macro in the register arrays advances by one 32-bit word (`+0x4`). The chunk starts in the middle of the `MON_CONFIG` array and ends at the file's `#endif`.

## APIs And Data Shape

The public API exposed by this chunk is a generated set of C preprocessor constants for MMIO register offsets. Driver code includes this header and uses these constants with register access helpers such as `WREG32`, `RREG32`, `gaudi2_memset_device_lbw`, and offset arithmetic.

The macro naming convention encodes the hardware block and indexed register:

- `MON_CONFIG_N` configures monitor `N`. Its bit layout is defined in `dcore0_sync_mngr_objs_masks.h` with fields including `LONG_SOB`, `CQ_EN`, `WR_NUM`, `LBW_EN`, `MSB_SID`, and `LONG_HIGH_GROUP`.
- `MON_STATUS_N` exposes monitor status for monitor `N`. The mask header defines `VALID`, `PENDING`, `PROT`, and `PRIV` fields.
- `SM_SEC_N` exposes security vectors for sync-manager object regions.
- `SM_PRIV_N` exposes privilege vectors for sync-manager object regions.

The address map is contiguous across the families visible here: the last config address `0x4111FFC` is followed by status base `0x4112000`; the status region ends at `0x4113FFC`, followed by `SM_SEC_0` at `0x4114000`; `SM_SEC_639` at `0x41149FC` is followed by an address gap before `SM_PRIV_0` at `0x4115000`.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior comes from code that interprets these constants as MMIO offsets.

Important visible control-flow implications in consumers:

- Monitor initialization code computes `offset = first_available_user_mon[0] * 4`, then uses `mmDCORE0_SYNC_MNGR_OBJS_MON_STATUS_0 + offset` and `mmDCORE0_SYNC_MNGR_OBJS_MON_CONFIG_0 + offset` as bases for bulk initialization.
- The size of the monitor region is computed using `mmDCORE0_SYNC_MNGR_OBJS_SM_SEC_0 - mmDCORE0_SYNC_MNGR_OBJS_MON_STATUS_0`, so the transition from `MON_STATUS` to `SM_SEC` in this chunk is part of a runtime range boundary.
- `gaudi2P.h` derives `DCORE_NUM_OF_MONITORS` from `mmDCORE0_SYNC_MNGR_OBJS_MON_STATUS_2047` and `_0`; this chunk contains both endpoints and therefore establishes the monitor count as 2048.

## State And Invariants

The state represented here is immutable generated hardware metadata. There are no variables, functions, or local mutable state.

Key invariants:

- All indexed macros are 32-bit register offsets with a fixed 4-byte stride.
- `MON_STATUS` is a full 2048-entry array, matching monitor indexing used elsewhere in the driver.
- `SM_SEC` and `SM_PRIV` are full 640-entry arrays.
- `MON_CONFIG` is only partially present in this chunk; indexes `0` through `1736` are defined in earlier lines.
- The include guard closes at line 43543, so any later append to this header would be outside the guard unless the generated file structure changes.

## Dependencies

Direct dependencies and consumers visible from repository references:

- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2.c` uses monitor config/status offsets for monitor programming, user monitor initialization, and LBW memset operations.
- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2P.h` computes `DCORE_NUM_OF_MONITORS` from the status macro endpoints and uses `SM_OBJS_BLOCK_SIZE` from the broader sync-manager object map.
- `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_masks.h` provides the field masks for the register families in this chunk.
- Other DCORE register headers likely mirror this address layout with a DCORE offset; driver loops add `DCORE_OFFSET` to program equivalent blocks on other dcores.

## Risks

The main maintenance risk is accidental drift in generated offsets. A single incorrect value can redirect a register access to a different monitor, to a security/privilege vector, or into a reserved gap.

The monitor region boundaries are especially sensitive. Driver code bulk-writes from `MON_STATUS_0` to `SM_SEC_0` and from `MON_CONFIG_0` using a size derived from the same boundary. If the contiguous address assumptions are broken, initialization can under-clear active monitors or overwrite unrelated sync-manager state.

The `SM_SEC` and `SM_PRIV` arrays are security-sensitive by name and mask layout. Mis-indexing or stale generated values could expose or deny access to sync-manager objects in ways that are difficult to diagnose from higher-level code.

Because this is marked auto-generated, manual edits are likely to be overwritten or become inconsistent with sibling generated mask/register headers. Correct fixes should go through the generator or upstream register database.

## Unresolved Cross-Chunk References

The chunk begins inside the `MON_CONFIG` array. The base macro `mmDCORE0_SYNC_MNGR_OBJS_MON_CONFIG_0`, indexes `0..1736`, and the earlier monitor payload/arm register families are outside this chunk but are required to understand full monitor programming.

Field semantics are not defined in this file; they come from `dcore0_sync_mngr_objs_masks.h` and from hardware documentation for the `SOB_OBJS` prototype.

This chunk is for DCORE0 only. Driver loops that add `DCORE_OFFSET` depend on equivalent layouts for other dcores, but those sibling generated headers are outside this chunk.
