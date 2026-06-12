# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/error.ml

## Purpose
Centralizes logging, warnings, immediate errors, delayed error categories, and strict-mode grammar-warning escalation.

## Important APIs/Data Structures
- Global output switch: `enabled`, `enable`, `disable`.
- Logging frontends: `logG`, `logA`, `logC`.
- Reporting functions: `error`, `warning`, `errorp`.
- Delayed error mechanism: abstract `category`, `new_category`, `signal`, `exit_if`.
- Shared category `grammatical_error` and wrapper `grammar_warning`.

## Control Flow
On startup, the module suppresses output during `--infer-read-reply` to avoid duplicated messages across Menhir’s two-pass inference protocol. `display` formats positions then dispatches to either `Printf.kfprintf` or `Printf.ikfprintf` depending on `enabled`. Immediate errors terminate with exit code 1, while category-based signals just mark a mutable flag until `exit_if` is called.

## Dependencies
Uses `Stdcompat`, `Settings`, `Positions`, `Printf`, and standard stderr output.

## Integration Points
Nearly every front-end and analysis module reports through this API. The delayed-category path is especially important where Menhir wants to accumulate multiple grammar problems before aborting.

## Risks
The design is process-global and mutable, so message suppression is coarse-grained. Errors exit the process directly rather than raising typed exceptions, which simplifies command-line behavior but reduces composability.

## Test/Build Signals
Correctness is visible through CLI behavior: message deduplication during inference, strict-mode escalation, and grouped diagnostics before exit. Compile-time checks mainly cover formatting/type issues.
