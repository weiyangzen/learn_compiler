# Chunk Research: chunk_d6cbc002171e_0001

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h`
Line range: 1-9405

## Scope

This chunk is the opening slice of an auto-generated Gaudi2 ASIC register-address header for `DCORE0_SYNC_MNGR_OBJS`, prototype `SOB_OBJS`. It contains the license/generation banner, the include guard, the block heading, and the first 4,692 sync object register address macros:

- `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_0` at `0x4100000`
- through `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_4691` at `0x410494C`

The visible sequence is linear and 32-bit-register aligned: `SOB_OBJ_N = 0x4100000 + (N * 4)`. The next macro, `SOB_OBJ_4692`, starts immediately after this chunk at line 9407, so this range ends cleanly after a complete macro definition but in the middle of the larger SOB register array.

## APIs And Data Defined

- Defines the include guard `ASIC_REG_DCORE0_SYNC_MNGR_OBJS_REGS_H_`.
- Exposes preprocessor constants for memory-mapped Gaudi2 dcore0 sync manager SOB registers.
- Provides register addresses only; there are no C declarations, functions, types, inline helpers, or storage objects in this chunk.
- The macro naming convention is `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_<index>`, matching the broader HabanaLabs register header convention where `mm*` symbols are raw device register offsets.
- The chunk covers SOB indexes `0..4691`. The complete SOB region continues later to `SOB_OBJ_8191`, and `gaudi2P.h` derives `DCORE_NUM_OF_SOB` from `SOB_OBJ_8191` and `SOB_OBJ_0`.

## Control Flow

There is no executable control flow in this header chunk. Runtime control flow reaches these constants through Gaudi2 driver code that computes sync object offsets from SOB IDs:

- Reset paths write zero to `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_0 + sob_id * 4`.
- Monitor setup paths program monitor payload addresses to target a SOB address, commonly `CFG_BASE + mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_0 + sob_offset`.
- Completion paths write increment/decrement payloads into SOB registers using masks from sync manager object mask headers.
- Polling and test queue paths read or poll SOB addresses computed from the base macro plus a queue-derived SOB offset.

Most consumers use `SOB_OBJ_0` as a base and compute offsets dynamically rather than naming individual `SOB_OBJ_N` macros. The per-index macros still define the authoritative generated address map and are used by size/range calculations elsewhere.

## State And Data Effects

- This chunk itself has no state effects; it only defines constants for build-time substitution.
- The underlying hardware registers represent Gaudi2 sync objects. Driver writes can reset SOB state, increment or decrement counters, and trigger monitor/completion behavior depending on payload bits.
- SOB payload layout is not defined in this chunk. Related masks define visible fields such as `VAL`, `LONG_SOB`, `TRACE_EVICT`, and `INC`; Gaudi2-local masks also add a `SIGN` bit used for decrement payloads.
- Correct state behavior depends on preserving the 4-byte stride and index-to-address relationship. A wrong address shifts sync operations to the wrong hardware object, which can corrupt queue completion, MSI-X doorbell, decoder interrupt, KDMA, or test queue synchronization.

## Dependencies

- Included indirectly by broader Gaudi2 register headers used from `gaudi2P.h`, `gaudi2.c`, and related Gaudi2 driver files.
- Address block base is also represented as `mmDCORE0_SYNC_MNGR_OBJS_BASE` in `gaudi2_blocks_linux_driver.h`.
- Field definitions for SOB payloads live in `dcore0_sync_mngr_objs_masks.h`, including `DCORE0_SYNC_MNGR_OBJS_SOB_OBJ_VAL_MASK`, `LONG_SOB_MASK`, `TRACE_EVICT_MASK`, and `INC_MASK`.
- Additional Gaudi2 driver-local SOB sign field definitions live in `gaudi2_masks.h`.
- Register access depends on common HabanaLabs helpers/macros such as `WREG32`, `RREG32`, `FIELD_PREP`, `lower_32_bits`, `upper_32_bits`, `CFG_BASE`, and `DCORE_OFFSET`.
- Consumers depend on device properties such as `first_available_user_sob`, reserved SOB IDs, queue IDs, monitor IDs, and dcore counts defined outside this chunk.

## Risks And Invariants

- This is marked auto-generated and should not be manually edited without the generator/source register database.
- The main invariant is address arithmetic: every visible macro advances by exactly 4 bytes from the previous one.
- The visible range is only part of the full SOB array. Code that assumes this chunk contains all SOB definitions would undercount; the complete dcore0 SOB span runs through `SOB_OBJ_8191`, followed by monitor payload registers.
- Consumers often compute `SOB_OBJ_0 + sob_id * sizeof(u32)` directly. Bounds checking is therefore enforced by higher-level SOB allocation/reservation logic, not by these macros.
- Several driver paths use SOB IDs derived from queues, decoders, KDMA completion, and user-visible resources. Any mismatch between allocated SOB IDs and this register map can produce silent synchronization failures rather than compile-time errors.
- Security and memory clear paths compute ranges from later symbols such as `MON_PAY_ADDRL_0` and from `DCORE_OFFSET`. Those symbols are outside this chunk, so local inspection alone cannot validate the full protected or cleared register span.

## Unresolved Cross-Chunk References

- `SOB_OBJ_4692..SOB_OBJ_8191` continue after this chunk and are required to validate the complete SOB object array.
- `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_0`, monitor status/config/arm registers, and `SM_SEC_0` are outside this chunk but are used with `SOB_OBJ_0` for range sizing, monitor programming, and security configuration.
- The generated source or register database for this header is not visible here.
- The full include graph that brings this header into `gaudi2_regs.h` and `gaudi2P.h` is outside the chunk.
- Runtime validation of SOB IDs, reserved SOB ranges, and user SOB allocation lives in Gaudi2 driver code outside this source range.
