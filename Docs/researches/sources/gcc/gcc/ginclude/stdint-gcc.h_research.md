# Research: sources/gcc/gcc/ginclude/stdint-gcc.h

## Purpose
This header is GCC's fallback implementation of `<stdint.h>`. It defines exact-width, least-width, fast-width, pointer-width, and max-width integer typedefs along with their limits, constants, and newer width macros from compiler predefined type information.

## Important APIs/Data Structures
- Typedef families: `int8_t`..`int64_t`, `uint8_t`..`uint64_t`, `int_least*`, `int_fast*`, `intptr_t`, `uintptr_t`, `intmax_t`, `uintmax_t`.
- Limit macros: `INT8_MAX`, `UINT64_MAX`, `PTRDIFF_MAX`, `SIZE_MAX`, `WCHAR_MIN`, `WINT_MAX`, etc.
- Constant macros: `INT8_C`, `UINTMAX_C`, and related families.
- C23/TS 18661 width macros: `INT8_WIDTH`, `INTPTR_WIDTH`, `SIZE_WIDTH`, `WCHAR_WIDTH`, and version macro `__STDC_VERSION_STDINT_H__`.

## Control Flow
The file is preprocessor-only. It defines types when corresponding compiler predefined type macros exist, then conditionally exposes limits and constant macros based on `__cplusplus`, `__STDC_LIMIT_MACROS`, and `__STDC_CONSTANT_MACROS`. Additional width macros are exposed only in newer standards or IEC 60559 extension modes.

## Dependencies
It depends on compiler predefined macros like `__INT8_TYPE__`, `__UINTPTR_TYPE__`, `__INTMAX_MAX__`, `__SIZE_MAX__`, `__INT8_C`, and the width macros for newer standards. It has no local includes.

## Integration Points
`stdint-wrap.h` uses this file as the fallback path for freestanding or non-hosted compilation. More generally, this header is GCC's bridge between compiler target knowledge and the standard integer type API.

## Risks
Correctness depends entirely on the compiler's builtin type/limit macro set being internally consistent. The C++ gating around limit and constant macros also means inclusion behavior changes with dialect and macro configuration, which can surprise consumers.

## Test/Build Signals
Compile and preprocess tests across hosted/freestanding builds, C/C++, and multiple targets are the key signal. ABI-sensitive tests should verify widths and limit values match the target backend.
