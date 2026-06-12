# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.00/gc.mli

## Purpose
This file captures the OCaml 4.00 public interface for `gc` inside `stdcompat`. Its role is to pin runtime I/O and process-facing primitives so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `stat`, `quick_stat`, `counters`, `get`, `set`, `minor`, `major_slice`, `major`, `full_major`, `compact`, .... The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `external stat : unit -> stat = "caml_gc_stat"`
- `external quick_stat : unit -> stat = "caml_gc_quick_stat"`
- `external counters : unit -> (float * float * float) = "caml_gc_counters"`
- `external get : unit -> control = "caml_gc_get"`
- `external set : control -> unit = "caml_gc_set"`
- `external minor : unit -> unit = "caml_gc_minor"`
- `external major_slice : int -> int = "caml_gc_major_slice"`
- `external major : unit -> unit = "caml_gc_major"`
- `external full_major : unit -> unit = "caml_gc_full_major"`
- `external compact : unit -> unit = "caml_gc_compaction"`
- `val print_stat : out_channel -> unit`
- `val allocated_bytes : unit -> float`
- `val finalise : ('a -> unit) -> 'a -> unit`
- `val finalise_release : unit -> unit`
- `val create_alarm : (unit -> unit) -> alarm`
- `val delete_alarm : alarm -> unit`

Key type definitions include `type stat`, `type control`, `type alarm`.

Representative type/module entries:
- `type stat = { minor_words: float ; promoted_words: float ; major_words: float ; minor_collections: int ; major_collections: int ; heap_words: int ; heap_chunks: int ; live_words: int ; live_blocks: int ; free_words: int ; free_blocks: int ; largest_free: int ; fragments: int ; compactions: int ; top_heap_words: int ; stack_size: int }`
- `type control = { mutable minor_heap_size: int ; mutable major_heap_increment: int ; mutable space_overhead: int ; mutable verbose: int ; mutable max_overhead: int ; mutable stack_limit: int ; mutable allocation_policy: int }`
- `type alarm`

## Control Flow
Most functions are direct runtime hooks rather than algorithmic pipelines in this file. Callers invoke primitives, the OCaml runtime performs the underlying effect, and control either returns normally or raises documented exceptions for invalid state.

## Dependencies
No explicit capitalized module references appear in the interface text; dependencies are mostly built-in types and runtime conventions.

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls. `external` declarations indicate ABI-level integration with OCaml runtime primitives or C stubs.

## Risks
Key risks include the surface depends on runtime primitives, so behavior can differ across compiler versions or runtime configurations; several operations expose unsafe, low-level, or GC-sensitive semantics that are easy to misuse from compatibility code.

## Test/Build Signals
The path under `interfaces/4.00` is itself a build signal: this file is meant to mirror the OCaml 4.00 signature surface for `stdcompat`. Successful builds require the expected runtime primitive names and calling conventions to remain available. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
