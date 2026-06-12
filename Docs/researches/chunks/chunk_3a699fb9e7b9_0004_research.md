# Chunk Research: chunk_3a699fb9e7b9_0004

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`
Line range: 7474-7503

## Scope

This chunk is the final DIDT indirect-register offset block for the GFX 9.2.1 graphics core register header. It defines preprocessor constants for TCP throttling, TCP EDC programming, DIDT stall event counters, late `*_CTRL1` registers for SQ/DB/TD/TCP blocks, and then closes the include guard with `#endif`.

The source file is generated-style register metadata: it exposes numeric register offsets, not executable code. The chunk depends on earlier file context for the `_gc_9_2_1_OFFSET_HEADER` include guard and for the preceding DIDT register sequence beginning before line 7474.

## APIs And Exposed Symbols

The chunk contributes these public C preprocessor APIs:

- TCP throttle and weighting offsets: `ixDIDT_TCP_THROTTLE_CNTL0` at `0x006d`, `ixDIDT_TCP_THROTTLE_CNTL1` at `0x006e`, `ixDIDT_TCP_THROTTLE_CNTL_STATUS` at `0x006f`, `ixDIDT_TCP_WEIGHT0_3` at `0x0070`, `ixDIDT_TCP_WEIGHT4_7` at `0x0071`, and `ixDIDT_TCP_WEIGHT8_11` at `0x0072`.
- TCP EDC offsets: `ixDIDT_TCP_EDC_CTRL` at `0x0073`, `ixDIDT_TCP_THROTTLE_CTRL` at `0x0074`, `ixDIDT_TCP_EDC_STALL_PATTERN_1_2` through `ixDIDT_TCP_EDC_STALL_PATTERN_7` at `0x0075`-`0x0078`, and `ixDIDT_TCP_EDC_STALL_DELAY_1`/`_2` at `0x007a`/`0x007b`.
- Stall event counter offsets: `ixDIDT_SQ_STALL_EVENT_COUNTER` through `ixDIDT_DBR_STALL_EVENT_COUNTER` at `0x00a0`-`0x00a4`.
- Final block control and threshold offsets: `ixDIDT_SQ_CTRL1`, `ixDIDT_SQ_EDC_THRESHOLD`, `ixDIDT_DB_CTRL1`, `ixDIDT_DB_EDC_THRESHOLD`, `ixDIDT_TD_CTRL1`, `ixDIDT_TD_EDC_THRESHOLD`, `ixDIDT_TCP_CTRL1`, and `ixDIDT_TCP_EDC_THRESHOLD` at `0x00b0`-`0x00b7`.

There are no functions, types, structs, enums, or inline helpers in this chunk. Consumers use these names as compile-time constants for indirect DIDT register access.

## Control Flow

There is no runtime control flow. The only preprocessing flow is the file-level include guard, opened near the top of the file as `_gc_9_2_1_OFFSET_HEADER` and closed by the `#endif` on line 7503. The macro definitions become visible only when the guard has not already been defined by a prior include.

The register sequence itself is ordered by DIDT indirect-register offset. The lines continue a TCP DIDT register run from the previous chunk and then jump from `0x007b` to the stall-event counter range at `0x00a0`, then to the control/threshold range at `0x00b0`.

## State And Data Model

The state represented here is hardware address metadata:

- `ix*` names denote indirect register indices rather than memory-mapped `mm*` register offsets with base-index companions.
- The symbols are untyped integer macro constants. They carry no register field layout, access size, volatility, or read/write policy by themselves.
- The DIDT blocks referenced by names are SQ, DB, TD, TCP, and DBR. Within this chunk, TCP has the densest coverage: throttle controls, weighting registers, EDC control, EDC stall patterns, and stall delays.
- Field-level state such as `EDC_EN`, `MIN_POWER`, `MAX_POWER`, threshold masks, and stall-pattern masks must come from matching `gc_9_2_1_sh_mask.h` definitions or compatible generated mask headers.

## Dependencies

Direct dependencies visible in the chunk:

- C preprocessor macro semantics.
- The include guard opened earlier in the same file.
- AMD GPU DIDT register naming conventions used across generated ASIC register headers.

External consumers are expected to pair these offsets with register-access helpers and indirect register spaces. Repo-wide references show analogous DIDT macros being consumed by power-management code through indirect-register programming paths such as `cgs_read_ind_register`, `cgs_write_ind_register`, `REG_SET_FIELD`, and table-driven PowerTune entries. This chunk only supplies offsets; those consumers provide the device object, DIDT indirect-register selector, read/write sequencing, and field masks.

## Risks And Invariants

- Offset correctness is critical. A single incorrect value silently redirects power/throttle programming or counter reads to the wrong DIDT register.
- The gap between `0x0078` and `0x007a` is intentional in the visible sequence; adding a guessed `0x0079` symbol would risk inventing hardware metadata not present in this generated header.
- `ixDIDT_TCP_EDC_THRESHOLD` is `0x00b7` here, while older/non-GC headers can define a similarly named TCP EDC threshold at a different offset. Cross-generation code must include the correct ASIC-specific header.
- `ixDIDT_TCP_THROTTLE_CTRL` uses offset `0x0074`; in some older DIDT layouts a nearby TCP EDC threshold symbol may occupy `0x0074`. That makes include selection and symbol provenance important when comparing SMU7/GFX7/GFX8-era code to GFX9.2.1.
- Because these are macros, duplicate definitions from another included ASIC header would become preprocessor conflicts or, worse, accidental value reuse if include ordering hides the mismatch.
- The closing `#endif` terminates the entire file. Any later generated offsets would need to be inserted before this line.

## Unresolved Cross-Chunk References

- The preceding chunk defines the start of the TCP DIDT block, including `ixDIDT_TCP_CTRL0`, `ixDIDT_TCP_CTRL2`, stall controls, stall patterns, and `ixDIDT_TCP_MPD_SCALE_FACTOR`; those names provide the sequence context for lines 7474-7487.
- Earlier chunks define the corresponding SQ, DB, TD, and DBR DIDT control/throttle/EDC offsets. This chunk references those hardware blocks only through event counters and final `CTRL1`/threshold registers.
- The matching shift/mask definitions are outside this offset header, likely in the same ASIC family's `*_sh_mask.h` file. This chunk alone cannot identify valid bitfields for any listed register.
- Runtime users and table initializers are outside this file. The exact call sites that program GFX 9.2.1 DIDT TCP throttling/EDC state must be resolved in driver power-management chunks.
