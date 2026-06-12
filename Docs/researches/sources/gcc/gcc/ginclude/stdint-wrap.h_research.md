# Research: sources/gcc/gcc/ginclude/stdint-wrap.h

## Purpose
This wrapper decides whether GCC should use the system `<stdint.h>` or fall back to GCC's internal `stdint-gcc.h`. It smooths over C++ macro requirements and pedantic diagnostics when delegating to the next header.

## Important APIs/Data Structures
- Include guard `_GCC_WRAP_STDINT_H`.
- Hosted path: `#include_next <stdint.h>` with `__STDC_LIMIT_MACROS` and `__STDC_CONSTANT_MACROS` enabled for C++11+.
- Fallback path: direct include of `"stdint-gcc.h"` when `__STDC_HOSTED__` is false.

## Control Flow
The preprocessor chooses the hosted or freestanding branch based on `__STDC_HOSTED__`. In hosted C++11+ mode it forces the limit and constant macro gates on before including the system header, and temporarily suppresses `-Wpedantic` around `include_next`.

## Dependencies
It depends on the existence of a host `<stdint.h>` in hosted mode and on the local `stdint-gcc.h` fallback in freestanding mode. It also relies on `#pragma GCC diagnostic`.

## Integration Points
This file is the dispatch layer between GCC's internal stdint implementation and the host libc's version. That makes it a small but important integration point for freestanding toolchains and C++ consumers expecting limit macros.

## Risks
Using `include_next` means search-path order must be correct. The wrapper also assumes that forcing the C++ macro gates is desirable in hosted mode; if a system header has unusual behavior, this could expose more macros than expected.

## Test/Build Signals
Relevant coverage includes hosted versus freestanding builds and C++ inclusion tests checking that the limit/constant macros are visible. Failures are usually immediate preprocessing or macro-surface mismatches.
