# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.11/marshal.mli

## Purpose
This file captures the OCaml 3.11 public interface for `marshal` inside `stdcompat`. Its role is to pin runtime I/O and process-facing primitives so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `to_channel`, `to_string`, `to_buffer`, `from_channel`, `from_string`, `header_size`, `data_size`, `total_size`. The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val to_channel : out_channel -> 'a -> extern_flags list -> unit`
- `external to_string : 'a -> extern_flags list -> string = "caml_output_value_to_string"`
- `val to_buffer : string -> int -> int -> 'a -> extern_flags list -> int`
- `val from_channel : in_channel -> 'a`
- `val from_string : string -> int -> 'a`
- `val header_size : int`
- `val data_size : string -> int -> int`
- `val total_size : string -> int -> int`

Key type definitions include `type extern_flags`.

Representative type/module entries:
- `type extern_flags = | No_sharing | Closures`

## Control Flow
Most functions are direct runtime hooks rather than algorithmic pipelines in this file. Callers invoke primitives, the OCaml runtime performs the underlying effect, and control either returns normally or raises documented exceptions for invalid state.

## Dependencies
No explicit capitalized module references appear in the interface text; dependencies are mostly built-in types and runtime conventions.

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls. `external` declarations indicate ABI-level integration with OCaml runtime primitives or C stubs.

## Risks
Key risks include the surface depends on runtime primitives, so behavior can differ across compiler versions or runtime configurations; several operations expose unsafe, low-level, or GC-sensitive semantics that are easy to misuse from compatibility code.

## Test/Build Signals
The path under `interfaces/3.11` is itself a build signal: this file is meant to mirror the OCaml 3.11 signature surface for `stdcompat`. Successful builds require the expected runtime primitive names and calling conventions to remain available. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
