# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/5.2/stdlib.mli

## Purpose
This file records the versioned standard-library surface that re-exports fundamental types, modules, and operators. Within `stdcompat-current`, it acts as a compatibility snapshot rather than an implementation file, letting the bundle preserve the OCaml 5.2 module surface for consumers that need version-aware standard-library access.

## Important APIs/data structures
Exported types include `fpclass =`, `in_channel`, `out_channel`, `open_flag =`. Nested module surface includes `module LargeFile :`, `module Arg = Arg`, `module Array = Array`, `module ArrayLabels = ArrayLabels`. Representative value bindings are `invalid_arg : string -> 'a`, `failwith : string -> 'a`, `min : 'a -> 'a -> 'a`, `max : 'a -> 'a -> 'a`, `abs : int -> int`, `max_int : int`. Declared exceptions include `Exit`, `Match_failure of (string * int * int)`, `Assert_failure of (string * int * int)`.

## Control flow
As an `.mli` snapshot, the file is declarative rather than executable: it defines the contract that implementations and consumers must follow. Several exports accept higher-order callbacks, so practical control flow is inverted into user-supplied functions during iteration, folding, or scoped resource handling. Functor and nested-module exports also add a compile-time control path where users instantiate specialized modules before invoking runtime operations.

## Dependencies
Cross-module type references mention `Seq`, `Buffer`, `Domain`, `Either`, `Format`, `Lexing`, `Scanf`, `Printf`, `Random`, `Gc`, `Int32`, `Int64`, `Nativeint`. The file also depends on the OCaml compiler's signature syntax because it is a captured standard-library interface rather than handwritten implementation code. It is version-scoped under `interfaces/5.2`, so downstream consumers should treat it as a compatibility snapshot for that compiler release.

## Integration points
This interface participates in the `stdcompat-current` compatibility layer by pinning one module surface for a specific OCaml release. The `tools/dump_interfaces.sh` script and `interface_dumper` utility are the obvious producers for these snapshots, so regeneration is tool-driven rather than manually maintained. Functor exports and nested signatures make this file an integration hub for callers that need compile-time specialization, not just runtime linking. The public types intentionally line up with OCaml runtime I/O primitives, which keeps call sites source-compatible with upstream standard-library code.

## Risks
The main risk is semantic drift: this file captures an upstream interface, so accidental edits can silently break cross-version compatibility or mismatch the real runtime implementation. Several exported concepts are low-level enough that unit tests alone may not surface portability or soundness problems.

## Test/build signals
There is no executable logic in this snapshot, so the main validation signal is whether downstream code type-checks against the expected OCaml release. The checked-in location under `interfaces/5.2` is itself a build signal: it implies this signature was dumped for OCaml 5.2 and should match that compiler's view of the module. Repository-local regeneration signals live in `tools/Makefile`, `tools/dump_interfaces.sh`, and `tools/interface_dumper.ml`, which together define how these files are rebuilt and compared.
