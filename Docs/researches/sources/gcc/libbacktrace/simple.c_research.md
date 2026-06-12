# Research: sources/gcc/libbacktrace/simple.c

## Purpose
Implements `backtrace_simple`, the low-overhead stack walker that returns only program counters rather than full file/line/function metadata.

## Important APIs and Data Structures
- `backtrace_simple` is the exported wrapper.
- `simple_unwind` is the `_Unwind_Backtrace` callback.
- `struct backtrace_simple_data` carries skip count, callbacks, opaque user data, and the final return code.

## Control Flow
`backtrace_simple` fills `backtrace_simple_data`, increments the requested skip count to hide itself, and starts `_Unwind_Backtrace`. Each unwind step extracts the instruction pointer, decrements it when the PC points after the current instruction, skips initial frames, and invokes the user callback. A nonzero callback result stops unwinding by returning `_URC_END_OF_STACK`.

## Dependencies
Depends on GCC unwinder interfaces from `unwind.h` and compile-time feature test `HAVE_GETIPINFO`.

## Integration Points
This is the unwind-backed counterpart to the stub implementation in `nounwind.c` and is directly exercised by tests like `mtest.c`. Higher-level code can pair returned PCs with `backtrace_syminfo` when full source info is unnecessary or unavailable.

## Risks
Correct PC adjustment is architecture-sensitive; decrementing the PC at the wrong time shifts lookups into adjacent instructions or symbols. The unused `state` and `error_callback` fields in `backtrace_simple_data` signal an intentionally thin wrapper, so richer unwind failures are not surfaced here.

## Test/Build Signals
`mtest.c` explicitly validates `backtrace_simple` frame ordering and symbol resolution. Successful compilation requires unwind support and the surrounding configuration to select this file instead of `nounwind.c`.
