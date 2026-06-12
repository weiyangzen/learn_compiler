# Research: sources/coccinelle/engine/asttomember.mli

## Purpose
The interface for the rule-to-membership translator used by the engine's filtering logic. It documents that `asttomember` returns nested lists of `(predicate * modif)` descriptors.

## Important APIs/Data Structures
- It exports `val asttomember : Ast_cocci.rule -> Ast_cocci.meta_name list list -> (Lib_engine.predicate * Ast_cocci.meta_name Ast_ctl.modif) list list list`.
- Visible OCaml definitions and type/module names include `asttomember`.

## Control Flow
There is no runtime control flow in the interface itself; the important content is the exported function signature.

## Dependencies
- Dependencies are implicit and come from the surrounding Coccinelle tree rather than from local imports or includes.

## Integration Points
The file integrates with Coccinelle's core OCaml engine, either as a public interface, an internal translator/checker, or a build hook for that library.

## Risks
Engine modules rely on shared AST invariants, global flags, and cross-module assumptions; subtle upstream AST or control-flow changes can break correctness without obvious local errors.

## Test/Build Signals
Build confidence comes from successful OCaml compilation into the engine library and from broader `spatch` regression suites that exercise the exported translators and checkers transitively.
