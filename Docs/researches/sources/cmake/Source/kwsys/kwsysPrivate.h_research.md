# Research: sources/cmake/Source/kwsys/kwsysPrivate.h

## Purpose
`kwsysPrivate.h` is a small internal-only adapter header that standardizes how kwsys implementation files include generated namespaced headers and refer to the configured namespace as a string.

## Important APIs/Data Structures
The important macros are `KWSYS_HEADER(x)`, which expands an include target into `<KWSYS_NAMESPACE/x>`, and `KWSYS_NAMESPACE_STRING`, which stringifies the configured namespace token.

## Control Flow
The header hard-fails unless `KWSYS_NAMESPACE` is already defined, then defines its helper macros, and finally hard-fails again on double inclusion. There is no runtime behavior.

## Dependencies
Its only hard dependency is a configured `KWSYS_NAMESPACE` macro supplied by the build system or public kwsys headers.

## Integration Points
Every listed C and C++ kwsys test source includes this header before using `KWSYS_HEADER(...)`. `testDynamicLoader.cxx` also relies on `KWSYS_NAMESPACE_STRING` when constructing the generated test library name.

## Risks
Because this file is pure preprocessor plumbing, its failures are mostly integration failures: missing namespace configuration, accidental use outside kwsys translation units, or double inclusion in an unexpected order.

## Test/Build Signals
The strongest signal is compile-time success. Any failure here blocks nearly every listed kwsys test and utility source because they all rely on the namespaced include indirection.
