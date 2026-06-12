# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.09/gc.mli

## Purpose
`gc.mli` is the OCaml 4.09 signature snapshot for `Gc` inside `stdcompat`, exposing the compatibility surface that downstream code can compile against without inspecting an implementation file. It describes a runtime-facing subsystem where the interface matters for embedding, command-line parsing, parser support, exception reporting, or interaction with the OCaml runtime.

## Important APIs/data structures
Key type declarations include `stat`, `control`, `alarm`, which define the module's main data model. Notable exported operations include `stat`, `quick_stat`, `counters`, `minor_words`, `get`, `set`, `minor`, `major_slice`.

## Control flow
This is a declarative interface, so execution order is not implemented here. The file instead groups declarations by lifecycle concerns, which shows how clients are expected to construct values, pass them across module boundaries, and observe results.

## Dependencies
External declarations also reveal dependencies on the OCaml runtime primitives and C stubs that back low-level operations. The same module is versioned alongside `4.09, 4.10`, so build-time selection depends on which compiler interface snapshot `stdcompat` chooses.

## Integration points
This file integrates into `stdcompat` as the `4.09`-specific public face of `Gc`, allowing consumers to compile against a normalized standard-library API even when upstream OCaml releases differ.

## Risks
Because this is a compatibility interface, even small signature drift can break downstream builds that expect exact type shapes or value names. Low-level externals couple the contract to OCaml runtime details, so portability and backend changes are a maintenance risk. The semantics depend on runtime behavior such as garbage collection, object identity, or serialization format, which is harder to reason about than pure value transformations.

## Test/build signals
The primary build signal is the path itself: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.09/gc.mli` sits under a versioned `interfaces` snapshot, so the file is meant to participate in compiler-version compatibility selection rather than standalone execution. External bindings imply that successful builds must link the expected OCaml runtime primitives or C stubs for this compiler line. There are no inline test hooks or build scripts in the file, so validation is likely indirect through packages that compile against this signature.
