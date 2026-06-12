# Research: sources/cmake/Tests/RunCMake/CMP0156/lib4.c

## Purpose
Minimal C source used by CMP0156 link-line de-duplication tests. It contributes one node in the static/shared-library graph that the CMake policy fixture links and builds.

## Important APIs/Data Structures
Exports or defines functions `lib4` and references extern symbols `none`. The file's only data structure is the compiler/linker symbol table implied by those declarations.
Policy markers visible in this file: None declared in this file.

## Control Flow
Control flow is intentionally trivial: `#if defined(_WIN32) | __declspec(dllimport) | #endif |   void lib3(void); | void lib4(void) | {`. The file exists to shape link dependencies rather than runtime behavior.

## Dependencies
Depends on sibling C sources and the CMP0156 CMake fixtures that place it into `STATIC`, `SHARED`, or executable targets.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Integrated via `CMP0156-Common.cmake`, `CMP0156-Common-Imported.cmake`, or subdirectory `CMakeLists.txt` files that build and link the target graph.

## Risks
Because the runtime logic is trivial, the main risk is accidental signature or linkage changes that stop exercising duplicate-library handling or circular dependency resolution.

## Test/Build Signals
Build signal comes from successful compile/link in the CMP0156 build runs; source preview: `#if defined(_WIN32) | __declspec(dllimport) | #endif |   void lib3(void); | void lib4(void) | {`.
Listed source size: 90 bytes.
