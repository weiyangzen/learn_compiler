# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.08/format.mli

## Purpose
This interface file declares pretty-printing boxes, formatters, tag handling, and typed printing combinators. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Key types: `type formatter`; `type geometry = { max_indent: int ; margin: int }`; `type stag = ..`; `type tag = string`; `type stag += | String_tag of tag`
- Representative exports: `type formatter`; `val pp_open_box : formatter -> int -> unit`; `val open_box : int -> unit`; `val pp_close_box : formatter -> unit -> unit`; `val close_box : unit -> unit`; `val pp_open_hbox : formatter -> unit -> unit`; `val open_hbox : unit -> unit`; `val pp_open_vbox : formatter -> int -> unit`

## Control Flow
- Callers supply typed format descriptors; the runtime walks those descriptors to sequence writes, while the `k*` variants resume through user-provided continuations after formatting completes.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.08` under `stdcompat-current`
- typed format-string values
- continuation-aware format descriptors
- buffer accumulators
- OCaml output channels
- immutable string values

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.08`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.
- Visible module references tie this interface to adjacent Stdlib/runtime modules: `Buffer`.

## Risks
- Several operations are stateful or side-effecting, so ordering matters and tests should cover mutation, resource lifetimes, and interactions with shared global state.
- Typed formatting/scanning APIs are powerful but sensitive to mismatched format expectations, which tend to fail at runtime or through confusing type errors during integration.

## Test/Build Signals
- The file lives under `interfaces/4.08`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.08` API surface reproduced here.
- As an `.mli`, it contributes API-shape checks more than standalone behavior; build failures will usually appear as signature mismatches in downstream implementation or consumer compilation.
