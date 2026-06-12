# Chunk Research: chunk_133a46af4c39_0002

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h`  
Line range: 9406-18575

## Scope and Purpose

This chunk is a middle slice of the auto-generated Gaudi2 DCORE0 sync manager object register map. The file header outside this chunk identifies the source as generated hardware register definitions for `DCORE0_SYNC_MNGR_OBJS` with prototype `SOB_OBJS`; this slice contains only preprocessor `#define` constants and no executable C, structs, enums, functions, or inline helpers.

The visible definitions cover:

- The tail of the 8192-entry sync object register array: `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_4692` through `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_8191`.
- The beginning of the 2048-entry monitor payload low-address register array: `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_0` through `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_1084`.

All visible addresses are 32-bit MMIO register offsets in a single contiguous DCORE0 sync-manager object address space. The slice crosses the exact boundary from SOB object registers ending at `0x4107FFC` to monitor payload low-address registers beginning at `0x4108000`.

## APIs and Exports

This chunk exports macro constants consumed by driver code through `gaudi2_regs.h`, which includes this generated register header. The visible macro families are regular indexed arrays:

- `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_N`: sync object register `N`. In this chunk `N` runs from 4692 to 8191. The visible formula is `0x4100000 + 4 * N`, ending with `SOB_OBJ_8191 = 0x4107FFC`.
- `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_N`: monitor payload address low register `N`. In this chunk `N` runs from 0 to 1084. The visible formula is `0x4108000 + 4 * N`, ending in this chunk with `MON_PAY_ADDRL_1084 = 0x41090F0`.

The chunk does not define bit fields for the registers. Those are provided by the paired masks header:

- `DCORE0_SYNC_MNGR_OBJS_SOB_OBJ_VAL_MASK`, `LONG_SOB_MASK`, `TRACE_EVICT_MASK`, and `INC_MASK` describe writable fields in SOB object registers.
- `DCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_ADDRL_MASK` covers all 32 bits of the monitor payload low address register.
- The HabanaLabs Gaudi2-specific `gaudi2_masks.h` also adds sign-field helpers for SOB object values.

Because the macros are plain constants, the API contract is compile-time substitution. Callers normally do not use the individual high-numbered macros directly; they derive offsets from base macros such as `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_0` and `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_0`, with this chunk providing the generated symbolic coverage and the terminal `SOB_OBJ_8191` constant used for sizing.

## Control Flow

There is no runtime control flow in this chunk. The only flow-relevant structure is the generated ordering of address constants:

1. The prior chunk starts the `SOB_OBJ` macro sequence at `SOB_OBJ_0`.
2. This chunk continues the sequence from `SOB_OBJ_4692` at `0x4104950`.
3. The SOB sequence increments monotonically by 4 bytes per index until `SOB_OBJ_8191` at `0x4107FFC`.
4. The next line begins `MON_PAY_ADDRL_0` at `0x4108000`, so the monitor payload low-address array immediately follows the SOB array without a gap.
5. This chunk continues `MON_PAY_ADDRL` through `MON_PAY_ADDRL_1084` at `0x41090F0`; later chunk content continues the same family through `MON_PAY_ADDRL_2047`.

Driver control flow that depends on these constants appears in Gaudi2 runtime code outside this header. Examples visible from repository references include computing SOB counts from `SOB_OBJ_8191 - SOB_OBJ_0`, initializing monitor payload addresses with `WREG32(mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_0 + mon_offset, ...)`, and sizing SOB mapping regions as `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_0 - mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_0`.

## State and Data Model

The chunk models hardware state, not software-owned state:

- SOB object registers hold synchronization object values and modifier bits. The associated masks indicate value bits, long-SOB selection, trace eviction, and increment semantics.
- Monitor payload low-address registers hold the low 32 bits of target addresses written when a monitor fires. Companion register families for high address, data, arm, config, and status are outside this chunk.
- Every visible register is 4-byte aligned. The generated names encode both the register family and array index, making the array stride explicit.

Important visible ranges:

- SOB subrange in chunk: indices 4692-8191, 3500 registers, address span `0x4104950` through `0x4107FFC`.
- MON_PAY_ADDRL subrange in chunk: indices 0-1084, 1085 registers, address span `0x4108000` through `0x41090F0`.
- Full arrays inferred from this file's generated pattern and adjacent lines: `SOB_OBJ_0..8191` and `MON_PAY_ADDRL_0..2047`.

The boundary at `0x4108000` is especially important because several callers treat `MON_PAY_ADDRL_0` as the exclusive end of the SOB object register window.

## Dependencies and Integration

Primary dependencies are generated-header relationships:

- `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_regs.h` includes this file, making the macros available to Gaudi2 driver implementation files.
- `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_masks.h` defines the bit masks for these register families.
- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2_masks.h` extends mask usage with Gaudi2-specific SOB sign helpers.
- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2P.h` derives `NUM_OF_SOBS_IN_DCORE` from `SOB_OBJ_8191` and `SOB_OBJ_0`, and derives `SM_OBJS_BLOCK_SIZE` from broader sync-manager object boundaries.
- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2.c` uses the base constants in MMIO reads and writes, monitor setup, SOB reset/completion paths, reserved SOB handling, user mapping calculations, and address/payload programming.

The macros are part of a larger generated memory map. The correctness of this chunk depends on the generator preserving index order, stride, and family boundaries consistently across all chunks of the file.

## Risks and Edge Cases

- Off-by-one errors around `SOB_OBJ_8191` would break `NUM_OF_SOBS_IN_DCORE` and any resource accounting that assumes exactly 8192 SOB registers per DCORE.
- The `SOB_OBJ` to `MON_PAY_ADDRL` boundary is used as a size delimiter. Moving `MON_PAY_ADDRL_0` or introducing a gap would affect user mapping and debug dump ranges that calculate `MON_PAY_ADDRL_0 - SOB_OBJ_0`.
- Callers commonly compute addresses as `base + id * 4`. Any future register stride change would require changes in driver logic, not just regenerated macro names.
- The chunk contains only DCORE0 addresses. Gaudi2 code may add `DCORE_OFFSET` or use equivalent generated headers for other DCOREs; mismatching DCORE base arithmetic with DCORE0 constants can direct MMIO to the wrong block.
- The header is auto-generated and marked "DO NOT EDIT"; manual edits risk desynchronizing this file from hardware specs and companion mask headers.
- Because `MON_PAY_ADDRL` stores only the low 32 bits of a payload address, correct monitor programming depends on the adjacent `MON_PAY_ADDRH` family outside this chunk.

## Unresolved Cross-Chunk References

- Lines before 9406 define the file guard, hardware block comments, `SOB_OBJ_0..4691`, and the macro family start needed to document the whole SOB array from its base.
- Lines after 18575 continue `MON_PAY_ADDRL_1085..2047`, then define the remaining monitor register families: `MON_PAY_ADDRH`, `MON_PAY_DATA`, `MON_ARM`, `MON_CONFIG`, `MON_STATUS`, `SM_SEC`, and `SM_PRIV`.
- The final merged per-file report should reconcile this chunk's boundary observations with later chunks where `MON_PAY_ADDRH_0`, `MON_PAY_DATA_0`, `MON_ARM_0`, `MON_CONFIG_0`, `MON_STATUS_0`, and `SM_SEC_0` establish later block sizes and monitor programming layout.
- This chunk references semantics supplied by companion masks and Gaudi2 driver code, but those files are outside the source path being chunked; their details should be treated as integration context rather than content owned by this chunk.
