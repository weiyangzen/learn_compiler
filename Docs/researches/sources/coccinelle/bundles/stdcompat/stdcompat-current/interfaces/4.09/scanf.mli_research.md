# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.09/scanf.mli

## Purpose
`scanf.mli` is the OCaml 4.09 signature snapshot for `Scanf` inside `stdcompat`, exposing the compatibility surface that downstream code can compile against without inspecting an implementation file. Its main role is to declare formatting or scanning combinators whose types encode usage patterns more strongly than comments would.

## Important APIs/data structures
Key type declarations include `in_channel`, `scanbuf = in_channel`, `file_name = string`, `('a, 'b, 'c, 'd) scanner`, which define the module's main data model. Notable exported operations include `stdin`, `open_in`, `open_in_bin`, `close_in`, `from_file`, `from_file_bin`, `from_string`, `from_function`. Exception surface: `Scan_failure`. Nested module contracts such as `Scanning` structure the public API. Referenced external module types like `Stdlib`, `Scanning` indicate which companion abstractions callers must compose with.

## Control flow
The signature encodes multiple control paths through explicit exceptions as well as return values. Even without implementation details, consumers can see which operations may short-circuit normal execution and therefore must be wrapped or allowed to escape.

## Dependencies
Direct signature references tie this module to `Stdlib`, `Scanning`.

## Integration points
This file integrates into `stdcompat` as the `4.09`-specific public face of `Scanf`, allowing consumers to compile against a normalized standard-library API even when upstream OCaml releases differ. Integration also happens through referenced modules such as `Stdlib`, `Scanning`, which means callers usually compose this interface with those companion modules rather than using it in isolation. Nested modules `Scanning` provide additional hooks for downstream code generation or typed instantiation. The API includes adapters that bridge this module to broader runtime pipelines such as sequences, buffers, lexers, or command-line processing.

## Risks
Because this is a compatibility interface, even small signature drift can break downstream builds that expect exact type shapes or value names. Exception-heavy entry points widen the behavioral surface and can hide error handling requirements from callers who look only at value names. These APIs encode control information in callbacks, format descriptors, or mutable runtime state, making misuse easy even when types compile.

## Test/build signals
The primary build signal is the path itself: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.09/scanf.mli` sits under a versioned `interfaces` snapshot, so the file is meant to participate in compiler-version compatibility selection rather than standalone execution. Referenced companion modules indicate that interface consistency across the sibling snapshot matters for successful type-checking. There are no inline test hooks or build scripts in the file, so validation is likely indirect through packages that compile against this signature.
