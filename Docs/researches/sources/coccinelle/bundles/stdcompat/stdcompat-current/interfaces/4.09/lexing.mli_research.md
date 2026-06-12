# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.09/lexing.mli

## Purpose
`lexing.mli` is the OCaml 4.09 signature snapshot for `Lexing` inside `stdcompat`, exposing the compatibility surface that downstream code can compile against without inspecting an implementation file. It describes a runtime-facing subsystem where the interface matters for embedding, command-line parsing, parser support, exception reporting, or interaction with the OCaml runtime.

## Important APIs/data structures
Key type declarations include `position`, `lexbuf`, `lex_tables`, which define the module's main data model. Notable exported operations include `dummy_pos`, `from_channel`, `from_string`, `from_function`, `with_positions`, `lexeme`, `lexeme_char`, `lexeme_start`.

## Control flow
This is a declarative interface, so execution order is not implemented here. The file instead groups declarations by lifecycle concerns, which shows how clients are expected to construct values, pass them across module boundaries, and observe results.

## Dependencies
The same module is versioned alongside `4.09, 4.10`, so build-time selection depends on which compiler interface snapshot `stdcompat` chooses.

## Integration points
This file integrates into `stdcompat` as the `4.09`-specific public face of `Lexing`, allowing consumers to compile against a normalized standard-library API even when upstream OCaml releases differ. The API includes adapters that bridge this module to broader runtime pipelines such as sequences, buffers, lexers, or command-line processing.

## Risks
Because this is a compatibility interface, even small signature drift can break downstream builds that expect exact type shapes or value names. These APIs encode control information in callbacks, format descriptors, or mutable runtime state, making misuse easy even when types compile.

## Test/build signals
The primary build signal is the path itself: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.09/lexing.mli` sits under a versioned `interfaces` snapshot, so the file is meant to participate in compiler-version compatibility selection rather than standalone execution. There are no inline test hooks or build scripts in the file, so validation is likely indirect through packages that compile against this signature.
