# Research: sources/coccinelle/engine/check_exhaustive_pattern.mli

## Purpose
An intentionally empty interface for the exhaustiveness-check module. Keeping the implementation private reinforces that the module is a build-time maintenance aid rather than a public API.

## Important APIs/Data Structures
- The file has no substantial public API of its own; its value lies in serving as a placeholder or fixture input.

## Control Flow
There is no control flow and no exported declarations.

## Dependencies
- Dependencies are implicit and come from the surrounding Coccinelle tree rather than from local imports or includes.

## Integration Points
The file integrates with Coccinelle's core OCaml engine, either as a public interface, an internal translator/checker, or a build hook for that library.

## Risks
Engine modules rely on shared AST invariants, global flags, and cross-module assumptions; subtle upstream AST or control-flow changes can break correctness without obvious local errors.

## Test/Build Signals
Build confidence comes from successful OCaml compilation into the engine library and from broader `spatch` regression suites that exercise the exported translators and checkers transitively.
