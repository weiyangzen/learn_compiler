# Research: sources/gcc/gcc/config/i386/x86intrin.h

## Purpose
This is the top-level convenience header for GCC x86 intrinsics. It collects the general-register subset plus broader SIMD and vendor-extension headers behind one include.

## Important APIs/Data Structures
- Public include guard `_X86INTRIN_H_INCLUDED`.
- Always includes `<x86gprintrin.h>`.
- On non-`__iamcu__` targets it additionally includes `<immintrin.h>`, `<mm3dnow.h>`, `<fma4intrin.h>`, and `<xopintrin.h>`.

## Control Flow
The file has only preprocessor control flow. After the include guard, it pulls in the general-purpose intrinsic set, skips advanced SIMD/vendor headers for `__iamcu__`, and otherwise exposes the full x86 intrinsic family.

## Dependencies
It depends entirely on subordinate public headers and their feature guards. The meaningful dependency is policy: this header defines what GCC considers the standard aggregate x86 intrinsic surface.

## Integration Points
User code includes this file to get a broad x86 intrinsic namespace without selecting individual headers. Changes here affect inclusion order, transitive type visibility, and which extensions are available by default.

## Risks
Because it is an umbrella header, most risks are transitive: inclusion-order changes can surface type conflicts, and exposing or hiding one subordinate header changes public API compatibility. The `__iamcu__` gate is especially important because it deliberately narrows the surface.

## Test/Build Signals
The file is header-only and tiny. Its main build signal is whether a translation unit including `<x86intrin.h>` sees the expected downstream declarations without duplicate definitions or forbidden-target diagnostics.
