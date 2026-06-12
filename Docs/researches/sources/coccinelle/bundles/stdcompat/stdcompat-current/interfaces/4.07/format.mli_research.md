# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.07/format.mli

## Purpose
This interface file declares pretty-printing boxes, formatters, tag handling, and typed printing combinators. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Key types: `type formatter`; `type tag = string`; `type formatter_out_functions = { out_string: string -> int -> int -> unit ; out_flush: unit -> unit ; out_newline: unit -> unit ; out_spaces...`; `type formatter_tag_functions = { mark_open_tag: tag -> string ; mark_close_tag: tag -> string ; print_open_tag: tag -> unit ; print_close_ta...`; `type symbolic_output_item = | Output_flush | Output_newline | Output_string of string | Output_spaces of int | Output_indent of int`
- Representative exports: `type formatter`; `val pp_open_box : formatter -> int -> unit`; `val open_box : int -> unit`; `val pp_close_box : formatter -> unit -> unit`; `val close_box : unit -> unit`; `val pp_open_hbox : formatter -> unit -> unit`; `val open_hbox : unit -> unit`; `val pp_open_vbox : formatter -> int -> unit`

## Control Flow
- Callers supply typed format descriptors; the runtime walks those descriptors to sequence writes, while the `k*` variants resume through user-provided continuations after formatting completes.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.07` under `stdcompat-current`
- typed format-string values
- continuation-aware format descriptors
- buffer accumulators
- OCaml output channels
- immutable string values

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.07`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.
- Visible module references tie this interface to adjacent Stdlib/runtime modules: `Buffer`.

## Risks
- Deprecated exports remain present for compatibility; callers that rely on them inherit migration debt and may differ from newer Stdlib usage patterns.
- Several operations are stateful or side-effecting, so ordering matters and tests should cover mutation, resource lifetimes, and interactions with shared global state.
- Typed formatting/scanning APIs are powerful but sensitive to mismatched format expectations, which tend to fail at runtime or through confusing type errors during integration.

## Test/Build Signals
- The file lives under `interfaces/4.07`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.07` API surface reproduced here.
- As an `.mli`, it contributes API-shape checks more than standalone behavior; build failures will usually appear as signature mismatches in downstream implementation or consumer compilation.
- Deprecation attributes are observable test/build signals too: warning-based builds should confirm the intended compatibility shims still emit the expected notices.
