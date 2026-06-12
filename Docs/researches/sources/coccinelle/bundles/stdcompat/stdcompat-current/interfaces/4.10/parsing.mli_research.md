# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.10/parsing.mli

## Purpose
`parsing.mli` is the OCaml 4.10 signature snapshot for `Parsing` inside `stdcompat`, exposing the compatibility surface that downstream code can compile against without inspecting an implementation file. It describes a runtime-facing subsystem where the interface matters for embedding, command-line parsing, parser support, exception reporting, or interaction with the OCaml runtime.

## Important APIs/data structures
Key type declarations include `parser_env`, `parse_tables`, which define the module's main data model. Notable exported operations include `symbol_start`, `symbol_end`, `rhs_start`, `rhs_end`, `symbol_start_pos`, `symbol_end_pos`, `rhs_start_pos`, `rhs_end_pos`. Exception surface: `Parse_error`, `YYexit`.

## Control flow
The signature encodes multiple control paths through explicit exceptions as well as return values. Even without implementation details, consumers can see which operations may short-circuit normal execution and therefore must be wrapped or allowed to escape.

## Dependencies
Direct signature references tie this module to `Lexing`, `Obj`. Those references show dependencies on sibling stdlib abstractions such as `Lexing`. The same module is versioned alongside `4.09, 4.10`, so build-time selection depends on which compiler interface snapshot `stdcompat` chooses.

## Integration points
This file integrates into `stdcompat` as the `4.10`-specific public face of `Parsing`, allowing consumers to compile against a normalized standard-library API even when upstream OCaml releases differ. Integration also happens through referenced modules such as `Lexing`, `Obj`, which means callers usually compose this interface with those companion modules rather than using it in isolation.

## Risks
Because this is a compatibility interface, even small signature drift can break downstream builds that expect exact type shapes or value names. Exception-heavy entry points widen the behavioral surface and can hide error handling requirements from callers who look only at value names. These APIs encode control information in callbacks, format descriptors, or mutable runtime state, making misuse easy even when types compile.

## Test/build signals
The primary build signal is the path itself: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.10/parsing.mli` sits under a versioned `interfaces` snapshot, so the file is meant to participate in compiler-version compatibility selection rather than standalone execution. Referenced companion modules indicate that interface consistency across the sibling snapshot matters for successful type-checking. There are no inline test hooks or build scripts in the file, so validation is likely indirect through packages that compile against this signature.
