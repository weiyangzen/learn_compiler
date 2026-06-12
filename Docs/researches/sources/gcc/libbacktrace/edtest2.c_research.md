# Research: sources/gcc/libbacktrace/edtest2.c

## Purpose
`edtest2.c` is the companion translation unit for the allocation-stress backtrace test. Its sole role is to place one stack frame in a separate source file so the primary test can verify that `libbacktrace` reports cross-file call chains correctly under forced allocator stress.

## Important APIs/Data Structures
- Declares external functions `f3(int, int)` and `f2(int)`.
- Defines `f2(int x)` as the only concrete symbol in the file.
- There are no local structs or complex data structures; the file is intentionally minimal.

## Control Flow
- `f2` receives the caller’s source line from `test1`.
- It calls `f3(x, __LINE__) + 3`, again returning a value explicitly to avoid tail-call elimination.
- `__LINE__` captures the source line within this file so `f3` can validate that the recorded backtrace frame points at the correct call site in the companion unit.
- No additional branches, state, or side effects exist in this file.

## Dependencies
- Intentionally contains no `#include` directives; the comment states this is deliberate.
- Depends on `f3` being defined in another translation unit and linked in.
- Participates in the broader test only through the call chain initiated by `edtest.c`.

## Integration Points
- This file is designed to be built together with `edtest.c`, where `f3` validates the frame corresponding to `f2`.
- The expected filename observed by the test is `edtest2_build.c`, so the build/test harness likely copies or renames this source before compilation to create deterministic debug-info file names.
- Because the file has no headers, it relies on simple ABI-compatible function declarations shared manually with the companion source.

## Risks
- The test value of this file depends on the build harness preserving its distinct debug-info identity; if it is compiled under a different filename than expected, the parent test will fail.
- The hand-written function declarations avoid header dependencies but also avoid compiler-checked interface sharing with the companion file.
- Any optimization that removes or folds the frame would weaken the intended cross-file validation, though the returned arithmetic is meant to reduce that risk.

## Test/Build Signals
- This file is part of a backtrace correctness test rather than a runtime component.
- Its use of `__LINE__` and a separate source file boundary is a direct signal that the build must emit usable line-table debug info for the test to pass.
- The absence of includes and minimal logic make it a clean signal carrier: failures around this file usually indicate build/debug-info issues rather than local algorithmic complexity.
