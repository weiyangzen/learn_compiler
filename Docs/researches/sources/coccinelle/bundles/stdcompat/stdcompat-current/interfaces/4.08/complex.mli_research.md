# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.08/complex.mli

## Purpose
This interface file declares complex-number arithmetic and transcendental operations. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Key types: `type t = { re: float ; im: float }`
- Representative exports: `type t = { re: float ; im: float }`; `val zero : t`; `val one : t`; `val i : t`; `val neg : t -> t`; `val conj : t -> t`; `val add : t -> t -> t`; `val sub : t -> t -> t`

## Control Flow
- The module is mostly a flat collection of value-level helpers, so control flow lives in the caller: each function performs one transformation, comparison, conversion, or traversal and returns directly.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.08` under `stdcompat-current`

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.08`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.

## Risks
- Several operations are stateful or side-effecting, so ordering matters and tests should cover mutation, resource lifetimes, and interactions with shared global state.

## Test/Build Signals
- The file lives under `interfaces/4.08`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.08` API surface reproduced here.
- As an `.mli`, it contributes API-shape checks more than standalone behavior; build failures will usually appear as signature mismatches in downstream implementation or consumer compilation.
