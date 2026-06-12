# Chunk Research: chunk_e7f622a88700_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h`
Line range: 5872-6028

## Scope

This chunk is the tail of the generated GC 10.1.0 register-default header. It contains only C preprocessor constants and the closing `#endif` for the file guard `_gc_10_1_0_DEFAULT_HEADER`. There are no functions, structs, inline helpers, or executable statements in this range.

The chunk covers two adjacent register-default groups:

- Final SQ wave/debug defaults for `ixSQ_WAVE_TTMP12_DEFAULT` through `ixSQ_INTERRUPT_WORD_WAVE_DEFAULT`.
- The `didtind` address block defaults for DIDT controls, stall patterns, EDC controls, delays, status/counter registers, and stall-event counters across SQ, DB, TD, and TCP sub-blocks.

## APIs And Exports

The public API surface is a set of macros named `*_DEFAULT`. Consumers include this header to obtain ASIC-specific reset/default values for GC 10.1.0 registers. The matching register addresses and bitfield masks are defined outside this chunk in companion headers such as `gc_10_1_0_offset.h` and `gc_10_1_0_sh_mask.h`.

Visible SQ wave/interrupt defaults:

- `ixSQ_WAVE_TTMP12_DEFAULT` through `ixSQ_WAVE_TTMP15_DEFAULT`
- `ixSQ_WAVE_M0_DEFAULT`
- `ixSQ_WAVE_EXEC_LO_DEFAULT` and `ixSQ_WAVE_EXEC_HI_DEFAULT`
- `ixSQ_WAVE_FLAT_SCRATCH_LO_DEFAULT`, `ixSQ_WAVE_FLAT_SCRATCH_HI_DEFAULT`, and `ixSQ_WAVE_FLAT_XNACK_MASK_DEFAULT`
- `ixSQ_INTERRUPT_WORD_AUTO_DEFAULT`, `ixSQ_INTERRUPT_WORD_ERROR_DEFAULT`, and `ixSQ_INTERRUPT_WORD_WAVE_DEFAULT`

Visible DIDT defaults are grouped by hardware client:

- `ixDIDT_SQ_*_DEFAULT` for shader queue DIDT control, stall, EDC, delay, status, overflow, rolling power delta, performance counter, and stall event counter registers.
- `ixDIDT_DB_*_DEFAULT` for depth block DIDT registers with a similar shape, but this chunk exposes only `EDC_STALL_DELAY_1` for DB.
- `ixDIDT_TD_*_DEFAULT` for texture data DIDT registers, including three EDC stall delay defaults.
- `ixDIDT_TCP_*_DEFAULT` for texture cache processor DIDT registers, including a wider `CTRL_OCP` default than SQ/DB/TD.

## Control Flow

There is no runtime control flow. Inclusion control is limited to the header guard opened earlier in the file and closed by the final `#endif` at line 6028. All values are resolved by the C preprocessor at compile time.

The only ordering signal inside the chunk is organizational:

1. It finishes an SQ wave-state/default area that began in an earlier chunk.
2. It starts the `// addressBlock: didtind` block at line 5887.
3. It lists DIDT default values in repeated SQ, DB, TD, TCP order.
4. It ends with four DIDT stall event counter defaults and the file guard terminator.

## State And Data Semantics

The macros represent immutable compile-time reset/default register data. Most state defaults are zero, especially status, overflow, performance counter, throttle, weight, release counter, delay, and wave-state registers.

Notable nonzero defaults in the DIDT groups:

- `CTRL0_DEFAULT = 0x0000ff00` for SQ, DB, TD, and TCP. Based on matching masks in `gc_10_1_0_sh_mask.h`, this populates the high-power threshold field while leaving visible enable/control bits cleared.
- `CTRL1_DEFAULT = 0x00ff00ff` and `CTRL2_DEFAULT = 0x18800004` for all four DIDT clients.
- `CTRL_OCP_DEFAULT = 0x000000ff` for SQ, DB, and TD, while TCP uses `0x0000ffff`. This is a client-specific difference and should not be normalized without hardware documentation.
- `STALL_CTRL_DEFAULT = 0x00fff000`, `TUNING_CTRL_DEFAULT = 0x00010004`, `STALL_AUTO_RELEASE_CTRL_DEFAULT = 0x00ffffff`, and `CTRL3_DEFAULT = 0x00038000` for all four clients.
- Stall pattern defaults repeat across all clients: `0x01010001`, `0x11110421`, `0x25291249`, and `0x00002aaa`.
- EDC defaults mirror the normal stall-pattern defaults, with `EDC_CTRL_DEFAULT = 0x00001c00` and `EDC_TIMER_PERIOD_DEFAULT = 0x00003fff`.

The trailing event counter defaults for SQ, DB, TD, and TCP are all zero, indicating counters begin cleared at the default level.

## Dependencies

This chunk depends on context from the rest of `gc_10_1_0_default.h`:

- The header guard and copyright/license text are outside this line range.
- Earlier chunks define preceding GC 10.1.0 default macros and the beginning of the SQ wave register group.
- The final `#endif` here closes a guard opened near the start of the file.

The macros are intended to be paired with generated companion files:

- `gc_10_1_0_offset.h` provides matching register address macros such as `ixSQ_WAVE_TTMP12`, `ixSQ_INTERRUPT_WORD_AUTO`, `ixDIDT_SQ_CTRL0`, `ixDIDT_TCP_CTRL_OCP`, and `ixDIDT_TCP_STALL_EVENT_COUNTER`.
- `gc_10_1_0_sh_mask.h` provides bitfield shifts and masks for registers in this chunk, such as `SQ_INTERRUPT_WORD_AUTO__*` and `DIDT_SQ_CTRL0__*`.

Within the inspected tree, `amdgpu/gfxhub_v2_0.c` includes `gc/gc_10_1_0_default.h` together with the matching offset and mask headers. Other GC 10.1.0 users include the offset and mask headers without necessarily including this default header.

## Risks

The main risk is hardware configuration drift. These constants are generated or vendor-sourced register defaults, and incorrect manual edits can change GPU initialization, diagnostics, throttling, or power-management assumptions.

Specific visible risks:

- The repeated SQ/DB/TD/TCP DIDT pattern makes copy/paste mistakes easy to miss. TCP's `CTRL_OCP_DEFAULT` differs from the other clients and is a likely source of accidental over-normalization.
- DB exposes fewer EDC stall delay macros in this chunk than SQ, TD, and TCP. That may be intentional register-layout asymmetry, but any code assuming every DIDT client has delay registers 1 through 3 would need confirmation from the offset/mask headers.
- Some matching masks use long constants with high bits, for example `SQ_INTERRUPT_WORD_AUTO` masks in the companion sh/mask header. Consumers must avoid truncation assumptions when manipulating these fields.
- Because this file is a header full of macros, symbol collisions or stale generated values would surface at compile time or during low-level GPU behavior, not as local type-checkable API failures.

## Unresolved Cross-Chunk References

- The start of the SQ wave default group is outside this chunk, so a merged report should connect `TTMP12` through `TTMP15` with `TTMP0` through `TTMP11` and any earlier SQ wave defaults.
- The header guard opening, include intent, and complete file-level ordering are outside this chunk.
- No direct writer or initializer code appears here. A file-level report should inspect consumers of `gc_10_1_0_default.h`, especially whether any code actually writes the DIDT defaults during initialization or whether these values are retained only as generated reference data.
- Hardware meaning for each DIDT field is only partially inferable from the companion mask names. Full semantics require the offset/mask chunks and any AMD register documentation or initialization code that uses these macros.
