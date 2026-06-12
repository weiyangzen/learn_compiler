# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.08/gc.mli

## Purpose
This interface file declares GC tuning records, statistics queries, alarms, and compaction/finalization hooks. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Key types: `type stat = { minor_words: float ; promoted_words: float ; major_words: float ; minor_collections: int ; major_collections: int ; heap_words...`; `type control = { mutable minor_heap_size: int ; mutable major_heap_increment: int ; mutable space_overhead: int ; mutable verbose: int ; mut...`; `type alarm`
- Representative exports: `type stat = { minor_words: float ; promoted_words: float ; major_words: float ; minor_collections: int ; major_collections: int ; heap_words...`; `type control = { mutable minor_heap_size: int ; mutable major_heap_increment: int ; mutable space_overhead: int ; mutable verbose: int ; mut...`; `external stat : unit -> stat = "caml_gc_stat"`; `external quick_stat : unit -> stat = "caml_gc_quick_stat"`; `external counters : unit -> (float * float * float) = "caml_gc_counters"`; `external minor_words : unit -> ((float)[@unboxed ]) = "caml_gc_minor_words" "caml_gc_minor_words_unboxed"`; `external get : unit -> control = "caml_gc_get"`; `external set : control -> unit = "caml_gc_set"`

## Control Flow
- The exported functions mostly broker runtime services: calls enter process-global or explicit runtime state, trigger side effects, and return observations or updated handles representing the new runtime state.
- Several operations are `external`, so their concrete execution path jumps straight into runtime primitives rather than OCaml code visible in this interface file.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.08` under `stdcompat-current`
- OCaml output channels
- mutable byte buffers
- OCaml runtime primitives or C stubs referenced by `external` declarations

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.08`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.
- Any implementation that satisfies this interface must preserve the runtime symbol contract named in the externals, which makes linker/runtime compatibility part of the integration boundary.

## Risks
- `external` bindings cross the OCaml/runtime boundary, so misuse can surface as runtime exceptions, platform-specific behavior, or invariants that the interface alone cannot enforce.
- Several operations are stateful or side-effecting, so ordering matters and tests should cover mutation, resource lifetimes, and interactions with shared global state.

## Test/Build Signals
- The file lives under `interfaces/4.08`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.08` API surface reproduced here.
- Because the interface declares runtime-backed externals, useful tests include compile/link coverage plus smoke tests that exercise the bound primitive on the target runtime.
