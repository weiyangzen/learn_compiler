# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.09/arg.mli

## Purpose
`arg.mli` is the OCaml 4.09 signature snapshot for `Arg` inside `stdcompat`, exposing the compatibility surface that downstream code can compile against without inspecting an implementation file. It describes a runtime-facing subsystem where the interface matters for embedding, command-line parsing, parser support, exception reporting, or interaction with the OCaml runtime.

## Important APIs/data structures
Key type declarations include `spec`, `key = string`, `doc = string`, `usage_msg = string`, `anon_fun = string -> unit`, which define the module's main data model. Notable exported operations include `parse`, `parse_dynamic`, `parse_argv`, `parse_argv_dynamic`, `parse_and_expand_argv_dynamic`, `parse_expand`, `usage`, `usage_string`. Exception surface: `Help`, `Bad`.

## Control flow
The signature suggests a command-line parsing pipeline: callers register option specifications, the parser walks argv left-to-right, option callbacks mutate user state, and `Help` or `Bad` exceptions provide early exits for usage or malformed input.

## Dependencies
Those references show dependencies on sibling stdlib abstractions such as `Set`. The same module is versioned alongside `4.09, 4.10`, so build-time selection depends on which compiler interface snapshot `stdcompat` chooses.

## Integration points
This file integrates into `stdcompat` as the `4.09`-specific public face of `Arg`, allowing consumers to compile against a normalized standard-library API even when upstream OCaml releases differ. The API includes adapters that bridge this module to broader runtime pipelines such as sequences, buffers, lexers, or command-line processing.

## Risks
Because this is a compatibility interface, even small signature drift can break downstream builds that expect exact type shapes or value names. Exception-heavy entry points widen the behavioral surface and can hide error handling requirements from callers who look only at value names.

## Test/build signals
The primary build signal is the path itself: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.09/arg.mli` sits under a versioned `interfaces` snapshot, so the file is meant to participate in compiler-version compatibility selection rather than standalone execution. There are no inline test hooks or build scripts in the file, so validation is likely indirect through packages that compile against this signature.
