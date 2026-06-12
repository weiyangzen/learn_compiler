# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/StaticVersion.mli

## Purpose
This interface exposes the version sentinel for MenhirLib `20181113`.

## Important APIs/Data Structures
- `val require_20181113 : unit` is the whole public contract.

## Control Flow
None at runtime; the signature exists for compile/link compatibility checks.

## Dependencies
None.

## Integration Points
Generated code or support modules can reference this symbol to force a dependency on the correct MenhirLib release.

## Risks
The interface cannot enforce use of the sentinel; compatibility protection only exists if callers actually reference it.

## Test/Build Signals
Build-time integration tests should confirm that code expecting this version fails cleanly when linked against a library missing `require_20181113`.
