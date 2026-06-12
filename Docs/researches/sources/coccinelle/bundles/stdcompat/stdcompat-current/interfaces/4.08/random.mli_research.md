# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.08/random.mli

## Purpose
This interface file declares pseudo-random generation APIs and explicit RNG state handling. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Key types: `type t`
- Nested modules/module aliases: `module State : sig`
- Representative exports: `val init : int -> unit`; `val full_init : int array -> unit`; `val self_init : unit -> unit`; `val bits : unit -> int`; `val int : int -> int`; `val int32 : Int32.t -> Int32.t`; `val nativeint : Nativeint.t -> Nativeint.t`; `val int64 : Int64.t -> Int64.t`

## Control Flow
- The exported functions mostly broker runtime services: calls enter process-global or explicit runtime state, trigger side effects, and return observations or updated handles representing the new runtime state.
- Nested modules split the surface into sub-protocols; callers typically enter through the parent module and then follow the nested module APIs for specialized state or data flows.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.08` under `stdcompat-current`
- 32-bit integer values
- 64-bit integer values
- native-width integer values

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.08`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.
- Nested modules provide the main integration seams, letting consumer code bind to subordinate state types or functor arguments without importing unrelated top-level modules.
- Visible module references tie this interface to adjacent Stdlib/runtime modules: `Int32`, `Int64`, `Nativeint`.

## Risks
- Several operations are stateful or side-effecting, so ordering matters and tests should cover mutation, resource lifetimes, and interactions with shared global state.

## Test/Build Signals
- The file lives under `interfaces/4.08`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.08` API surface reproduced here.
- As an `.mli`, it contributes API-shape checks more than standalone behavior; build failures will usually appear as signature mismatches in downstream implementation or consumer compilation.
- Functor/module-signature surfaces benefit from compilation tests that instantiate the module types, ensuring type equalities and variance annotations still match this interface.
