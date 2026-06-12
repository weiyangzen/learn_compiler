# Research: sources/coccinelle/python/no_pycocci.mli

## Purpose
Publishes the stubbed Python integration interface used in no-Python builds.

## Important APIs/Data Structures
Exports `StringMap`, `Pycocciexception`, state refs such as `initialised`, capability flag `python_support`, and the same operational functions exposed by the full Python backend.

## Control Flow
No implementation logic is in the interface. It guarantees that no-Python builds still satisfy the expected module contract.

## Dependencies
Its exposed types depend on standard `Map.Make(String)` output and generic OCaml polymorphism, but not on Python-specific types.

## Integration Points
Allows callers to compile against a uniform interface regardless of whether Python support is enabled.

## Risks
The interface similarity makes it easy for callers to assume functional parity with `yes_pycocci`, when the implementation is intentionally fail-fast.

## Test/Build Signals
Compilation against common callers is the main signal.
