# Research: sources/coccinelle/engine/Makefile

## Purpose
The build hook that declares the `engine` OCaml library and delegates real build behavior to the shared library makefile. It is the entry point that places the listed OCaml modules into the engine library build.

## Important APIs/Data Structures
- The file has no substantial public API of its own; its value lies in serving as a placeholder or fixture input.

## Control Flow
The file simply sets `LIBRARY=engine` and includes `../Makefile.library`, so all meaningful control flow lives in the shared build logic.

## Dependencies
- Its direct dependency is the parent `Makefile.library` contract and the module set compiled under the `engine` library name.

## Integration Points
The file integrates with Coccinelle's core OCaml engine, either as a public interface, an internal translator/checker, or a build hook for that library.

## Risks
Build scripts here assume surrounding tools and directory layout are already correct; failures are often environmental rather than logical.

## Test/Build Signals
The main signal is whether the declared targets execute cleanly with the expected tools installed and the surrounding demo assets present.
