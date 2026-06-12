# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-36.c

## Purpose
- Instantiates `builtin-arith-overflow-12.h` for signed `_BitInt(192)`.
- Provides second-template overflow coverage at a large but commonly used bit width.

## Important APIs/Data Structures
- Includes `../../c-c++-common/torture/builtin-arith-overflow-12.h`
- `TESTS(_BitInt(192), (-3138550867693340381917894711603833208051177722232017256447wb - 1), 3138550867693340381917894711603833208051177722232017256447wb)`
- Generated test functions are called from `main`.

## Control Flow
- The shared header emits test bodies when 192-bit support is available.
- `main` switches `T` into call mode and replays the same `TESTS(...)` list to execute every case.

## Dependencies
- `__BITINT_MAXWIDTH__ >= 192`
- GNU C23 mode
- Shared overflow harness header

## Integration Points
- Companion to `bitint-33.c` for comparing two overflow harness variants at 192 bits.
- Important for consistency across GCC builtin overflow expansion paths.

## Risks
- The file depends heavily on macro correctness in the shared header.
- Large signed boundaries can expose folding bugs before runtime even begins.

## Test/Build Signals
- `dg-do run` with `target bitint`.
- Uses `-std=gnu23`.
- Expensive optimization and LTO runs may be skipped.
