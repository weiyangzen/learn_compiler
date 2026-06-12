# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/5.1/arg.mli

## Purpose
Defines command-line argument specifications, parsing combinators, and usage-printing helpers for CLI front ends. This `arg` interface is the OCaml `5.1` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: `spec`, `key`, `doc`, `usage_msg`, `anon_fun`.
- Module and functor surface: none exposed at the signature level.
- Representative values/functions: `parse`, `parse_dynamic`, `parse_argv`, `parse_argv_dynamic`, `parse_and_expand_argv_dynamic`, `parse_expand`, `usage`, `usage_string`, `align`, `current`, `read_arg`, `read_arg0`.
- Low-level externals: none exposed at the signature level.
- Exceptions and error signals: `Help`, `Bad`.

## Control Flow
The expected flow is declaration-first: build an argument specification table, invoke a parser over command-line tokens, dispatch callbacks or accumulate configuration, then print usage on invalid inputs.

## Dependencies
- Explicit module references in the signature: none exposed at the signature level.
- Runtime/compiler primitive bindings: none exposed at the signature level.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `5.1`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It integrates at process startup, where programs declare specs, parse `Sys.argv`, and route results into configuration or callbacks. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- Several operations can signal failure through declared exceptions, so callers need explicit error-path coverage in addition to nominal behavior tests.

## Test/Build Signals
- Signature inventory from this file: `5` type declarations, `0` module types, `0` modules/functors, `14` `val` items, `0` `external` bindings, `2` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `5.1` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
