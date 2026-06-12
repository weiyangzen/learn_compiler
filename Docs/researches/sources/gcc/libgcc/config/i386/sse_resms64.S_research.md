# Research: sources/gcc/libgcc/config/i386/sse_resms64.S

## Purpose
Selects the SSE implementation of an MS-ABI-to-System-V register restore stub for x86-64 support code.

## Important APIs/Data Structures
The observable API in this file is only the `MS2SYSV_STUB_SSE` selector macro and the inclusion of `resms64.h`. The actual symbol bodies and preserved-register policy are delegated to that template header.

## Control Flow
Assembly expansion is entirely preprocessor-driven: define `MS2SYSV_STUB_SSE`, include `resms64.h`, and emit whatever stub implementation that header chooses for the SSE code path. This source contributes no extra branching or instructions of its own.

## Dependencies
Depends directly on `resms64.h` and indirectly on the x86 libgcc mixed-ABI support templates that recognize `MS2SYSV_STUB_SSE`.

## Integration Points
These files are integration shims in libgcc’s x86 ABI bridge layer. Build selection among SSE and AVX siblings decides which concrete save/restore stubs become available at runtime.

## Risks
Because the real behavior lives in the included template, this file is only correct if the template keeps honoring the `MS2SYSV_STUB_SSE` contract. Mis-selection at build time would silently pick the wrong register-save dialect.

## Test/Build Signals
Build signals are successful assembly with the selected template. Runtime signals come from correct cross-ABI calls that preserve the expected SSE-visible register state.
