# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/StaticVersion.ml

## Purpose
This file is a compile-time version marker. It defines a no-op value whose name encodes the Menhir release.

## Important APIs/Data Structures
- `require_20181113 = ()` is the entire implementation.

## Control Flow
There is no runtime control flow. The value exists so generated code or dependent modules can require this exact symbol during compilation or linking.

## Dependencies
None beyond the OCaml runtime.

## Integration Points
The matching `.mli` exposes the symbol. External generated artifacts can depend on this module to fail fast when linked against an incompatible MenhirLib version.

## Risks
The main risk is semantic invisibility: if consumers stop referencing this value, version skew would no longer be caught by the typechecker/linker.

## Test/Build Signals
The signal is entirely build-time. A compatibility test is whether code generated for version `20181113` links only when this symbol is present.
