# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/5.2/domain.mli

## Purpose
This file records multicore domain management, join handles, and domain-local storage. Within `stdcompat-current`, it acts as a compatibility snapshot rather than an implementation file, letting the bundle preserve the OCaml 5.2 module surface for consumers that need version-aware standard-library access.

## Important APIs/data structures
Exported types include `!'a t`, `id = private int`, `'a key`. Nested module surface includes `module DLS :`. Representative value bindings are `spawn : (unit -> 'a) -> 'a t`, `join : 'a t -> 'a`, `get_id : 'a t -> id`, `self : unit -> id`, `before_first_spawn : (unit -> unit) -> unit`, `at_exit : (unit -> unit) -> unit`.

## Control flow
As an `.mli` snapshot, the file is declarative rather than executable: it defines the contract that implementations and consumers must follow. Several exports accept higher-order callbacks, so practical control flow is inverted into user-supplied functions during iteration, folding, or scoped resource handling. The interface exposes synchronization or deferred-evaluation boundaries, so ordering and forcing behavior matter even though the implementation details live elsewhere. Functor and nested-module exports also add a compile-time control path where users instantiate specialized modules before invoking runtime operations.

## Dependencies
The file also depends on the OCaml compiler's signature syntax because it is a captured standard-library interface rather than handwritten implementation code. It is version-scoped under `interfaces/5.2`, so downstream consumers should treat it as a compatibility snapshot for that compiler release.

## Integration points
This interface participates in the `stdcompat-current` compatibility layer by pinning one module surface for a specific OCaml release. The `tools/dump_interfaces.sh` script and `interface_dumper` utility are the obvious producers for these snapshots, so regeneration is tool-driven rather than manually maintained. Functor exports and nested signatures make this file an integration hub for callers that need compile-time specialization, not just runtime linking.

## Risks
Concurrency introduces scheduling-sensitive bugs, shutdown ordering issues, and cross-domain resource ownership questions.

## Test/build signals
There is no executable logic in this snapshot, so the main validation signal is whether downstream code type-checks against the expected OCaml release. The checked-in location under `interfaces/5.2` is itself a build signal: it implies this signature was dumped for OCaml 5.2 and should match that compiler's view of the module. Repository-local regeneration signals live in `tools/Makefile`, `tools/dump_interfaces.sh`, and `tools/interface_dumper.ml`, which together define how these files are rebuilt and compared.
