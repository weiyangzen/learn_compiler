# Research: sources/coccinelle/engine/check_reachability.mli

## Purpose
The interface for reachability-consistency checking over CTL witness trees and control-flow graphs. It exposes the witness aliases used by callers and the `check_reachability` entry point.

## Important APIs/Data Structures
- The exported surface is `type witness`, `type triples`, and `val check_reachability : string -> triples -> Control_flow_c.cflow -> unit`.
- Visible OCaml definitions and type/module names include `witness`, `check_reachability`.

## Control Flow
As an interface file, it has no execution path beyond defining types and signatures.

## Dependencies
- Dependencies are implicit and come from the surrounding Coccinelle tree rather than from local imports or includes.

## Integration Points
The file integrates with Coccinelle's core OCaml engine, either as a public interface, an internal translator/checker, or a build hook for that library.

## Risks
Engine modules rely on shared AST invariants, global flags, and cross-module assumptions; subtle upstream AST or control-flow changes can break correctness without obvious local errors.

## Test/Build Signals
Build confidence comes from successful OCaml compilation into the engine library and from broader `spatch` regression suites that exercise the exported translators and checkers transitively.
