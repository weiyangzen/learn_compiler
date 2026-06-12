# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_ldm_geartab.h

## Purpose
Provides the fixed 256-entry gear-hash lookup table used by long distance matching to compute rolling split decisions cheaply.

## Important APIs/Data Structures
- `ZSTD_ldm_gearTab[256]` is a `static UNUSED_ATTR const U64` table.
- The file exposes data only; it does not declare callable functions.

## Control Flow
- Runtime control is external: `zstd_ldm.c` reads one table entry per byte in `ZSTD_ldm_gear_reset()` and `ZSTD_ldm_gear_feed()`.
- The table values are combined into a rolling hash by shift-and-add updates, and split points are detected by masking that rolling state.

## Dependencies
- Includes `../common/compiler.h` for `UNUSED_ATTR` and `../common/mem.h` for `U64`.
- Is consumed directly by `zstd_ldm.c`; there are no other visible integration hooks in the listed file set.

## Integration Points
- This table is part of the statistical behavior of LDM split detection. Any code that changes the table changes where split points are likely to occur, which in turn changes candidate selection, table density, and eventual long-distance sequences.

## Risks
- Because the values are hard-coded and opaque, accidental edits are high-impact and difficult to reason about locally.
- The `static` definition means each including translation unit gets its own copy; that is fine here because the intended usage is a single implementation file, but broad inclusion would duplicate read-only data.

## Test/Build Signals
- The main signal is indirect: LDM behavior, compression ratio, and performance profiles depend on this table remaining stable.
- Successful compilation confirms type/attribute compatibility, but only compression regression tests would detect semantic drift.
