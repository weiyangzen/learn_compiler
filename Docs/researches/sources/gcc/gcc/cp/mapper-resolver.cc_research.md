# Research: sources/gcc/gcc/cp/mapper-resolver.cc

## Purpose
`mapper-resolver.cc` is a thin adapter that embeds the shared resolver implementation from `c++tools` into the GCC C++ front end with networking explicitly disabled. It exists so the front end can reuse the common resolver code in an in-process configuration without duplicating the implementation.

## Important APIs and Data Structures
- There are no new public functions or classes defined here.
- The file sets `CODY_NETWORKING 0` before including `../../c++tools/resolver.cc`.
- By including the implementation file directly, it imports whatever resolver types and functions `resolver.cc` defines, notably the `module_resolver` used by `mapper-client.cc`.

## Control Flow
- Runtime behavior is entirely delegated to the included `resolver.cc`.
- This wrapper's only control decision is compile-time: it forces the included resolver implementation to build without networking awareness/support.
- Any calls into resolver functionality from the front end therefore execute the imported `c++tools` logic under that macro configuration.

## Dependencies
- GCC wrapper includes: `config.h`, `system.h`.
- Standard container-selection macros: `INCLUDE_STRING`, `INCLUDE_VECTOR`, `INCLUDE_ALGORITHM`, `INCLUDE_MAP`.
- Shared resolver implementation: `../../c++tools/resolver.cc`.

## Integration Points
- `mapper-client.cc` relies on the resolver types/functions made visible by this file when constructing an in-process mapper server.
- This file is a bridge between the GCC front end and the standalone `c++tools` resolver codebase.
- Macro configuration here affects the compiled behavior of the imported resolver without editing the shared source.

## Risks
- Directly including a `.cc` implementation file is fragile: build behavior depends on macro state and include order at the inclusion site.
- The wrapper intentionally hides networking support; if higher layers assume parity with externally built resolver binaries, behavior can diverge.
- Changes in `../../c++tools/resolver.cc` can have large downstream effects here even though this wrapper appears tiny.

## Test/Build Signals
- The strongest signal is successful compilation of the imported resolver under `CODY_NETWORKING 0`.
- Any runtime validation is indirect, showing up through mapper operations that use the in-process resolver backend.
- Include-time breakage from changed resolver dependencies or macro assumptions will surface immediately during the GCC C++ front-end build.
