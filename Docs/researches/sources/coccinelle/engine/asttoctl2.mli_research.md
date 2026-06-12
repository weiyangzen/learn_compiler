# Research: sources/coccinelle/engine/asttoctl2.mli

## Purpose
The public interface for the main AST-to-CTL translator. It exposes the richer metadata-aware contract used by the modern engine, including used-after and position information plus the split between `NONDECL` and `CODE` formulas.

## Important APIs/Data Structures
- The important exported items are `type cocci_predicate`, `type top_formula`, and the full `asttoctl` signature that accepts used-after, fresh-used-after, and position lists.
- Visible OCaml definitions and type/module names include `cocci_predicate`, `top_formula`, `asttoctl`.

## Control Flow
As an interface file, its role is declarative: it defines translation-related types and the signature of the `asttoctl` entry point.

## Dependencies
- Dependencies are implicit and come from the surrounding Coccinelle tree rather than from local imports or includes.

## Integration Points
The file integrates with Coccinelle's core OCaml engine, either as a public interface, an internal translator/checker, or a build hook for that library.

## Risks
Engine modules rely on shared AST invariants, global flags, and cross-module assumptions; subtle upstream AST or control-flow changes can break correctness without obvious local errors.

## Test/Build Signals
Build confidence comes from successful OCaml compilation into the engine library and from broader `spatch` regression suites that exercise the exported translators and checkers transitively.
