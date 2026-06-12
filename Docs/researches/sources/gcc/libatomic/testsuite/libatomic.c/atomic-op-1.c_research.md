# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-op-1.c
## Purpose
- Exhaustively checks byte-sized atomic read-modify-write operations for fetch-before, fetch-after, and result-ignored usage forms across all supported memory orders.

## Important APIs/Data Structures
- Uses `char` globals `v`, `count`, `res`, and constant `init`.
- Exercises `__atomic_fetch_add/sub/and/nand/xor/or`, `__atomic_add/sub/and/nand/xor/or_fetch`, and mixed result-ignored calls.

## Control Flow
- Groups tests by operation family, first validating return values for fetch-before forms, then return values for fetch-after forms, then final memory contents when the result is ignored.
- The `main` function runs every helper in sequence and aborts on the first contract violation.

## Dependencies
- Depends on the generated fetch-op runtime from `fop_n.c` and its specializations, plus DejaGnu execution.

## Integration Points
- Provides broad semantic coverage for 1-byte add/sub/and/nand/xor/or implementations and their memory-order plumbing.
- A failure often points directly at the shared `fop_n.c` template because all operation families are exercised here.

## Risks
- Still single-threaded; it checks arithmetic and return-value semantics, not contention behavior.
- Byte-sized bitwise tests are especially good at exposing subword masking bugs, but only for one alignment scenario.

## Test/Build Signals
- Passing demonstrates that all byte-sized read-modify-write APIs are present and semantically correct in direct use.
