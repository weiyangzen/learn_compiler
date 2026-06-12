# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.10/format.mli

## Purpose
`format.mli` is the OCaml 4.10 signature snapshot for `Format` inside `stdcompat`, exposing the compatibility surface that downstream code can compile against without inspecting an implementation file. Its main role is to declare formatting or scanning combinators whose types encode usage patterns more strongly than comments would.

## Important APIs/data structures
Key type declarations include `formatter`, `geometry = {`, `stag = ..`, `tag = string`, `stag +`, `formatter_out_functions`, which define the module's main data model. Notable exported operations include `pp_open_box`, `open_box`, `pp_close_box`, `close_box`, `pp_open_hbox`, `open_hbox`, `pp_open_vbox`, `open_vbox`. Referenced external module types like `Buffer` indicate which companion abstractions callers must compose with.

## Control flow
As an interface, the file does not execute code; the control-flow signal comes from how callers are expected to drive a formatter. The declarations move from box management, to primitive printers, to output backends and staged tag hooks, which implies a pipeline of opening layout state, emitting tokens, and flushing through a formatter-specific sink.

## Dependencies
Direct signature references tie this module to `Buffer`. Those references show dependencies on sibling stdlib abstractions such as `Buffer`. The same module is versioned alongside `4.09, 4.10`, so build-time selection depends on which compiler interface snapshot `stdcompat` chooses.

## Integration points
This file integrates into `stdcompat` as the `4.10`-specific public face of `Format`, allowing consumers to compile against a normalized standard-library API even when upstream OCaml releases differ. Integration also happens through referenced modules such as `Buffer`, which means callers usually compose this interface with those companion modules rather than using it in isolation. The API includes adapters that bridge this module to broader runtime pipelines such as sequences, buffers, lexers, or command-line processing.

## Risks
Because this is a compatibility interface, even small signature drift can break downstream builds that expect exact type shapes or value names. These APIs encode control information in callbacks, format descriptors, or mutable runtime state, making misuse easy even when types compile.

## Test/build signals
The primary build signal is the path itself: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.10/format.mli` sits under a versioned `interfaces` snapshot, so the file is meant to participate in compiler-version compatibility selection rather than standalone execution. Referenced companion modules indicate that interface consistency across the sibling snapshot matters for successful type-checking. There are no inline test hooks or build scripts in the file, so validation is likely indirect through packages that compile against this signature.
