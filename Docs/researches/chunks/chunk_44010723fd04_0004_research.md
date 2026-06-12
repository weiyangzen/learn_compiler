# Chunk Research: chunk_44010723fd04_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`
Line range: 7476-7483

## Scope

This chunk is the tail of the GC 9.1 register-offset header. It contains five `#define` macros for DIDT stall-event counter indirect-register indexes, followed by blank lines and the closing `#endif` for the `_gc_9_1_OFFSET_HEADER` include guard.

There are no functions, structs, enums, inline helpers, or executable statements in this range.

## APIs And Exports

The exported API surface is a set of C preprocessor constants:

- `ixDIDT_SQ_STALL_EVENT_COUNTER` = `0x00a0`
- `ixDIDT_DB_STALL_EVENT_COUNTER` = `0x00a1`
- `ixDIDT_TD_STALL_EVENT_COUNTER` = `0x00a2`
- `ixDIDT_TCP_STALL_EVENT_COUNTER` = `0x00a3`
- `ixDIDT_DBR_STALL_EVENT_COUNTER` = `0x00a4`

These names expose GC 9.1 DIDT counter register offsets for five graphics clients: SQ, DB, TD, TCP, and DBR. As `ix*` symbols, they belong to the indirect register namespace used by AMD GPU generated headers rather than normal MMIO `mm*` offsets.

## Control Flow

There is no runtime control flow. The macros are compile-time substitutions. The only preprocessor control-flow element visible in this chunk is the final `#endif`, which closes the header guard opened near the top of the file.

The constant ordering is sequential and client-oriented:

1. Shader Queue (`SQ`) counter at `0x00a0`.
2. Depth Block (`DB`) counter at `0x00a1`.
3. Texture/Data (`TD`) counter at `0x00a2`.
4. Texture Cache Processor (`TCP`) counter at `0x00a3`.
5. DBR counter at `0x00a4`.

## State And Data Semantics

The chunk represents immutable ASIC register metadata, not live state. The live state is in hardware counters addressed by these indirect offsets. Companion mask headers for nearby ASIC generations show the corresponding `DIDT_*_STALL_EVENT_COUNTER` field as a full 32-bit counter field starting at bit 0, so these macros should be treated as addresses or indexes for reading counter values rather than bit masks or reset values.

The contiguous values imply that the five DIDT clients share a compact counter register block. The prior lines in the same file contain DIDT DBR EDC status, delay, overflow, and rolling power delta offsets, so this chunk completes the DIDT indirect-address block and the file.

## Dependencies

This chunk depends on file-level context outside the requested range:

- The include guard `_gc_9_1_OFFSET_HEADER` starts near the top of `gc_9_1_offset.h`; line 7483 closes it.
- Earlier chunks define the rest of the GC 9.1 offset namespace, including related DIDT control and status registers.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v10_0.c` includes `gc/gc_9_1_offset.h`, so these symbols are available to that compilation unit.
- Companion headers such as `gc_9_1_sh_mask.h` and adjacent-generation headers provide bitfield masks and reset/default values for related DIDT registers.

Search results show identical offset values for these five counter macros in other GC 9.x offset headers, while GC 10.x headers move the first four counters to `0x00c0` through `0x00c3` and omit the DBR counter in the sampled headers. Consumers must keep ASIC-specific header selection correct.

## Risks

The main risk is treating these generated hardware offsets as ordinary software constants that can be renamed, deduplicated, or normalized across ASIC generations. The same macro names can map to different numeric offsets in other GC generations, and DBR coverage differs in later sampled headers.

Because these are indirect register indexes, using the wrong access path or mixing them with `mm*` direct MMIO offsets would produce incorrect hardware access. A caller also needs the matching DIDT field masks from the appropriate `gc_9_1_sh_mask.h`-style header if it decodes counter values.

The final `#endif` is structurally important. Removing or moving it would break the header guard and affect all inclusions of this oversized generated header.

## Unresolved Cross-Chunk References

- The opening include guard, license, and file-level naming conventions are outside this chunk.
- The rest of the DIDT register block, including control registers that clear stall-event counters, is defined in earlier chunks.
- The exact runtime read/write paths for these counters are not visible here. A merged file or subsystem report should connect these offsets to any indirect register access helpers and to power-management or diagnostics code that reads DIDT stall counters.
- Hardware-level meanings of the SQ, DB, TD, TCP, and DBR stall events require companion mask/default chunks or AMD register documentation.
