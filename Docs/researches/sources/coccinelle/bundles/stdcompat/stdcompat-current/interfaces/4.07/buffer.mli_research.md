# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.07/buffer.mli

## Purpose
This interface file declares mutable text/byte accumulation buffers and append helpers. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Key types: `type t`
- Representative exports: `type t`; `val create : int -> t`; `val contents : t -> string`; `val to_bytes : t -> bytes`; `val sub : t -> int -> int -> string`; `val blit : t -> int -> bytes -> int -> int -> unit`; `val nth : t -> int -> char`; `val length : t -> int`

## Control Flow
- Operations mutate hidden internal state in place; reads (`peek`, `find`, `contents`, `length`, etc.) observe that evolving state while iterators/folds traverse the current snapshot exposed by the implementation.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.07` under `stdcompat-current`
- OCaml output channels
- OCaml input channels
- lazy sequence streams
- Unicode scalar values
- mutable byte buffers
- immutable string values

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.07`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.
- Visible module references tie this interface to adjacent Stdlib/runtime modules: `Seq`, `Uchar`.

## Risks
- Low-level or unsafe entry points bypass normal type or bounds guarantees and can corrupt program assumptions if used outside narrow runtime-aware code paths.
- Several operations are stateful or side-effecting, so ordering matters and tests should cover mutation, resource lifetimes, and interactions with shared global state.

## Test/Build Signals
- The file lives under `interfaces/4.07`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.07` API surface reproduced here.
- As an `.mli`, it contributes API-shape checks more than standalone behavior; build failures will usually appear as signature mismatches in downstream implementation or consumer compilation.
- Streaming/stateful entry points merit behavior tests that cover exhaustion, incremental consumption, and position/state updates across repeated calls.
