# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/option.ml

## Purpose
`option.ml` provides a small compatibility/helper layer around OCaml options, including a project-specific “abort on missing value” projection helper.

## Important APIs/data structures
The APIs are `map`, `iter`, `fold`, `project`, `equal`, and `hash`. `project` is the outlier: instead of raising, it calls `exit 1` on `None`, assuming an error has already been reported.

## Control flow
All functions are straightforward pattern matches. `project` is the only nonlocal control path and is intentionally process-terminating.

## Dependencies
Only core OCaml and `Hashtbl.hash` are used.

## Integration points
The module is used where Menhir’s error-reporting code wants a conventional option API but occasionally needs a fatal projection after user-facing diagnostics were already emitted.

## Risks
`project` is easy to misuse because it hides process termination behind a value accessor. The module also overlaps conceptually with standard library option helpers, so callers may assume gentler failure semantics than it provides.

## Test/build signals
There are no direct tests here; confidence comes from higher-level error paths behaving consistently when missing values become fatal.
