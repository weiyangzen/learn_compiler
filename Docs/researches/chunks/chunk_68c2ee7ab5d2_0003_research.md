# Chunk Research: chunk_68c2ee7ab5d2_0003

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h`
Line range: 18576-27145

## Scope and Purpose

This chunk is a generated Gaudi2 ASIC register-address header segment for `DCORE0_SYNC_MNGR_OBJS`, whose prototype is identified near the top of the file as `SOB_OBJS`. It contains only preprocessor `#define` constants and blank separator lines. There are no functions, structs, inline helpers, conditionals, or executable control flow in the chunk.

The range covers three monitor payload register arrays:

- The tail of `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_*`, from monitor index 1085 through 2047.
- The full `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRH_*` array, from monitor index 0 through 2047.
- The beginning of `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_DATA_*`, from monitor index 0 through 1273.

These macros expose MMIO offsets for per-monitor payload programming in DCORE0's sync manager. Driver code uses the `_0` symbols as array bases and computes per-monitor addresses with `mon_id * sizeof(u32)` or `mon_id * 4`, so the regular 4-byte stride is the key API contract represented by this generated block.

## APIs and Constants

The chunk defines 4,285 register constants:

- `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_1085` through `_2047`: 963 constants, lines 18577-20501, addresses `0x41090F4` through `0x4109FFC`.
- `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRH_0` through `_2047`: 2,048 constants, lines 20503-24597, addresses `0x410A000` through `0x410BFFC`.
- `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_DATA_0` through `_1273`: 1,274 constants, lines 24599-27145, addresses `0x410C000` through `0x410D3E4`.

Each family is a dense 32-bit register array with one macro per monitor index and a 4-byte increment between adjacent indices:

- `MON_PAY_ADDRL_n = 0x4108000 + 4 * n`; this chunk begins at `n = 1085`.
- `MON_PAY_ADDRH_n = 0x410A000 + 4 * n`; this chunk contains the entire visible high-address array.
- `MON_PAY_DATA_n = 0x410C000 + 4 * n`; this chunk ends at `n = 1273`.

The matching mask header defines these fields as full-width 32-bit values:

- `DCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_ADDRL_MASK 0xFFFFFFFF`
- `DCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRH_ADDRH_MASK 0xFFFFFFFF`
- `DCORE0_SYNC_MNGR_OBJS_MON_PAY_DATA_DATA_MASK 0xFFFFFFFF`

## Control Flow

There is no runtime control flow in this chunk. The C preprocessor makes these symbols available to compilation units that include the generated register header.

The effective runtime behavior appears in consumers such as `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2.c`, where code programs monitor payloads by writing:

- low 32 bits of a target address to `MON_PAY_ADDRL_0 + mon_offset`,
- high 32 bits of that target address to `MON_PAY_ADDRH_0 + mon_offset`,
- payload data to `MON_PAY_DATA_0 + mon_offset`.

Those consumers assume `mon_offset` is `monitor_id * 4` and that the same monitor index selects corresponding low-address, high-address, and data registers.

## State and Data Model

This chunk contributes compile-time symbolic state only. It does not allocate storage or mutate driver state.

The represented hardware state is per-monitor payload configuration:

- `MON_PAY_ADDRL_n` stores the low 32 bits of the address written when monitor `n` fires.
- `MON_PAY_ADDRH_n` stores the high 32 bits of that address.
- `MON_PAY_DATA_n` stores the 32-bit payload written to the configured address.

The arrays are laid out as contiguous MMIO windows:

- `ADDRL`: `0x4108000-0x4109FFC` for 2048 entries, with this chunk covering only the second half.
- `ADDRH`: `0x410A000-0x410BFFC` for 2048 entries, fully covered here.
- `DATA`: starts at `0x410C000`, with this chunk covering entries 0-1273 and the next chunk expected to continue the remaining entries.

## Dependencies

The direct dependency is the surrounding generated header structure: include guards, SPDX/license text, and the `DCORE0_SYNC_MNGR_OBJS` register block declaration are outside this line range but required for normal inclusion.

Functional dependencies are external to this chunk:

- Gaudi2 driver code uses these macros through MMIO helpers such as `WREG32`.
- Address programming uses Linux helpers/macros such as `lower_32_bits`, `upper_32_bits`, and `CFG_BASE` in consumer code.
- Field meanings for related sync-manager registers come from `dcore0_sync_mngr_objs_masks.h`.
- The macro values must match the hardware register map generated for Gaudi2 DCORE0 sync-manager objects.

## Risks and Edge Cases

The primary risk is generated-map drift. If any address, index, or stride is changed manually, driver code that computes `base + mon_id * 4` can silently program the wrong monitor register.

The line range starts at a blank line immediately before `MON_PAY_ADDRL_1085`, so the `ADDRL` array begins in an earlier chunk. A reviewer looking only at this chunk cannot see `MON_PAY_ADDRL_0`, even though consumer code depends on that base symbol.

The line range ends at `MON_PAY_DATA_1273`, while the following line defines `MON_PAY_DATA_1274`. This means the `DATA` array is split across chunk boundaries. Any count or maximum-index conclusion about `MON_PAY_DATA` must be confirmed in the next chunk.

The `ADDRH` array is complete in this chunk and spans 2048 entries, matching the likely monitor count implied by the `ADDRL` tail ending at index 2047. The partial `DATA` coverage should not be interpreted as a shorter hardware array.

Because all field masks are full-width 32-bit masks, the header itself does not enforce address alignment, valid monitor IDs, or payload semantics. Bounds checking and monitor allocation correctness must come from driver logic outside this generated register map.

## Unresolved Cross-Chunk References

- `MON_PAY_ADDRL_0` through `MON_PAY_ADDRL_1084` are defined before this chunk and provide the base and first part of the low-address payload array.
- `MON_PAY_DATA_1274` and later entries continue after this chunk. The final `DATA` array size and last address are unresolved from this range alone.
- Related monitor configuration and arm registers, including `MON_CONFIG_*` and `MON_ARM_*`, are outside this chunk but are programmed together with payload address/data registers by Gaudi2 monitor setup code.
- The final per-file report should reconcile this chunk with adjacent chunks so the complete `MON_PAY_ADDRL`, `MON_PAY_ADDRH`, and `MON_PAY_DATA` register windows are documented consistently.
