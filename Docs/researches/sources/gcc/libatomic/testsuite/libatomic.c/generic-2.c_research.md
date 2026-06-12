# Research: sources/gcc/libatomic/testsuite/libatomic.c/generic-2.c
## Purpose
- Stress-tests libatomic's generic runtime entry points directly over many sizes and alignments, including overlapping exchange buffers and compare-exchange expected-value updates.

## Important APIs/Data Structures
- Declares runtime symbols `libat_load`, `libat_store`, `libat_exchange`, `libat_compare_exchange`, and `libat_is_lock_free` via explicit `__atomic_*` assembly names.
- Uses fixed-size byte arrays `a`, `b`, `c`, `pa`, and `pb` with `ALIGN = 16` and `MAX = 4*ALIGN`.

## Control Flow
- Initializes patterned source buffers, then iterates offsets `i` and sizes `j` across a broad matrix.
- `test_load` checks byte-exact extraction; `test_store` checks byte-exact insertion; `test_exch` checks both separate result buffers and the overlapping in-place case where `vptr == rptr`; `test_cas` checks success and failure behavior for arbitrary spans.

## Dependencies
- Depends directly on the generic runtime implementations in `gload.c`, `gstore.c`, `gexch.c`, and `gcas.c`, plus `memcpy`, `memcmp`, and `abort`.

## Integration Points
- This is the strongest integration test in the listed set for odd sizes, misaligned accesses, and buffer-overlap behavior in the generic runtime.
- It bypasses compiler builtin type shaping and calls the runtime entry points by symbol name.

## Risks
- Despite the wide size/alignment matrix, it remains single-threaded and does not test lock-free progress or memory-order interactions.
- `libat_is_lock_free` is declared but not exercised, so generic lock-free reporting is not covered here.

## Test/Build Signals
- Successful execution is a strong signal that the generic arbitrary-size fallback machinery preserves surrounding bytes and handles overlap correctly.
