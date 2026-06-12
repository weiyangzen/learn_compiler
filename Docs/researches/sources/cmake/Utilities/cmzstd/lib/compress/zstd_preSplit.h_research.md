# Research: sources/cmake/Utilities/cmzstd/lib/compress/zstd_preSplit.h

## Purpose
Declares the public interface for the block pre-splitting heuristic and defines the required workspace size for that routine.

## Important APIs/Data Structures
- `ZSTD_SLIPBLOCK_WORKSPACESIZE` is the required scratch-space size (`8208` bytes).
- `ZSTD_splitBlock()` is the sole public function; it accepts a block pointer, fixed block size, split-detection level, workspace pointer, and workspace size.

## Control Flow
- The header contains no runtime logic.
- Its comments define the usage contract:
  `level` must be in `[0, 4]`,
  `workspace` must be aligned for `size_t`,
  `wkspSize` must be at least `ZSTD_SLIPBLOCK_WORKSPACESIZE`,
  and `blockSize` must currently be exactly `128 KB`.

## Dependencies
- Includes only `<stddef.h>` for `size_t`.
- The implementation lives in `zstd_preSplit.c`, which assumes the constants and preconditions documented here.

## Integration Points
- This header is the boundary for any caller that wants a likely internal split point before normal compression logic runs.
- The fixed workspace contract allows callers to allocate scratch space without knowing the internal fingerprint structures.

## Risks
- The constant name is part of an ABI-like contract inside the codebase; mismatches between this value and implementation assumptions would cause buffer misuse.
- The “currently only 128 KB” restriction is documented but not abstracted, so callers must special-case smaller blocks themselves.

## Test/Build Signals
- Build coverage is trivial; the important signals are runtime contract checks in the implementation.
- Tests should validate that callers honoring the documented workspace and block-size rules receive stable split decisions across levels.
