# Research: sources/coccinelle/engine/asttoctl2.ml

## Purpose
The main translator from semantic-patch ASTs into CTL formulas used by the Coccinelle engine. It encodes control-flow, metavariable, modifier, quantifier, and dot-ellipsis semantics into a large recursive formula-building pipeline.

## Important APIs/Data Structures
- Key structures include `type cocci_predicate`, `type formula`, `type top_formula`, the CTL helper constructors like `ctl_and`/`ctl_ax`/`ctl_au`, and the exported `asttoctl` pipeline built on deep recursive translators such as `statement_list`, `statement`, `dots_and_nests`, and `top_level`.
- Visible OCaml definitions and type/module names include `onlyModif`, `exists`, `warning`, `this_rule`, `union`, `intersect`, `subset`, `foldl1`, `foldr1`, `xs`, `used_after`, `guard_to_strict`, `saved`, `string2var`, `ctl_and`, `ctl_or`, `ctl_or_fl`, `ctl_seqor`, `ctl_not`, `ctl_ax`.

## Control Flow
The module first defines global translation state such as `onlyModif`, `exists`, `used_after`, and `saved`, then builds a toolbox of CTL combinators and predicate constructors. From there it recursively preprocesses dots, computes before/after constraints, translates statement and expression subtrees into formulas, protects top-level cases, cleans up generated formulas, and finally exposes `asttoctl` as the top-level rule translator.

## Dependencies
- This module is tightly coupled to `Ast_cocci`, `Visitor_ast`, `Ast_ctl`, `Lib_engine`, and shared global flags or invariants from the wider matching engine.

## Integration Points
The file integrates with Coccinelle's core OCaml engine, either as a public interface, an internal translator/checker, or a build hook for that library.

## Risks
Engine modules rely on shared AST invariants, global flags, and cross-module assumptions; subtle upstream AST or control-flow changes can break correctness without obvious local errors.

## Test/Build Signals
Build confidence comes from successful OCaml compilation into the engine library and from broader `spatch` regression suites that exercise the exported translators and checkers transitively.
