# Research: sources/cmake/Tests/CustomTransitiveProperties/main.c

## Purpose
This file belongs to the custom-transitive-properties fixture that inspects transitive custom properties and link interface expansion and acts as an executable-side probe that returns success only when the expected build or runtime condition holds.

## Important APIs/data structures
- Function `main()` is defined here.

## Control flow
- `main()` executes a straight-line validation path through `static1()`, `object1()` before returning a pass/fail status.

## Dependencies
- Expects externally provided symbol `static1()`.
- Expects externally provided symbol `object1()`.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/ConfigSources/CMakeLists.txt`, `sources/cmake/Tests/CrossCompile/CMakeLists.txt`, `sources/cmake/Tests/Cuda/CXXStandardSetTwice/CMakeLists.txt`, `sources/cmake/Tests/Cuda/Complex/CMakeLists.txt`, `sources/cmake/Tests/Cuda/IncludePathNoToolkit/CMakeLists.txt`.
- Shares its directory with `CMakeLists.txt`, `check-args.c`, `check-common.cmake`, `check.cmake`, `main10.c`, which together define the fixture behavior.

## Risks
- The file is intentionally tiny, so the main risk is accidental breakage of the surrounding build wiring rather than complex internal state.

## Test/build signals
- Its behavior is observed indirectly by whether sibling targets configure, compile, and link successfully.
