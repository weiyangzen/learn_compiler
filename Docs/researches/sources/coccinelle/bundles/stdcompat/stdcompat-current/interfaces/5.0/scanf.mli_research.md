# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/5.0/scanf.mli

## Purpose
Defines the typed formatted-input DSL for scanning channels, strings, and standard input according to scanf-style formats. This `scanf` interface is the OCaml `5.0` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: `in_channel`, `scanbuf`, `file_name`, `scanner`, `scanner_opt`.
- Module and functor surface: `Scanning`.
- Representative values/functions: `stdin`, `open_in`, `open_in_bin`, `close_in`, `from_file`, `from_file_bin`, `from_string`, `from_function`, `from_channel`, `end_of_input`, `beginning_of_input`, `name_of_input`.
- Low-level externals: none exposed at the signature level.
- Exceptions and error signals: `Scan_failure`.

## Control Flow
The exposed API is pipeline-oriented: callers choose a destination or source, provide a typed format description, then the runtime walks that format to print or scan values in order.

## Dependencies
- Explicit module references in the signature: `Stdlib`, `Scanning`.
- Runtime/compiler primitive bindings: none exposed at the signature level.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `5.0`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It sits between user-defined printers/parsers and I/O destinations such as strings, buffers, channels, or `Format.formatter` values. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- Input scanning fails hard on format mismatches and partial consumption, so error paths are important for robust callers.
- Several operations can signal failure through declared exceptions, so callers need explicit error-path coverage in addition to nominal behavior tests.

## Test/Build Signals
- Signature inventory from this file: `5` type declarations, `0` module types, `1` modules/functors, `24` `val` items, `0` `external` bindings, `1` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `5.0` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
