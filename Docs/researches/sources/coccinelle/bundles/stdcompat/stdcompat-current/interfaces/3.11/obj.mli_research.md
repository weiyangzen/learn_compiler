# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.11/obj.mli

## Purpose
This file captures the OCaml 3.11 public interface for `obj` inside `stdcompat`. Its role is to pin low-level runtime object inspection and unsafe representation access so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `repr`, `obj`, `magic`, `is_block`, `is_int`, `tag`, `set_tag`, `size`, `field`, `set_field`, .... The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `external repr : 'a -> t = "%identity"`
- `external obj : t -> 'a = "%identity"`
- `external magic : 'a -> 'b = "%identity"`
- `external is_block : t -> bool = "caml_obj_is_block"`
- `external is_int : t -> bool = "%obj_is_int"`
- `external tag : t -> int = "caml_obj_tag"`
- `external set_tag : t -> int -> unit = "caml_obj_set_tag"`
- `external size : t -> int = "%obj_size"`
- `external field : t -> int -> t = "%obj_field"`
- `external set_field : t -> int -> t -> unit = "%obj_set_field"`
- `val double_field : t -> int -> float`
- `val set_double_field : t -> int -> float -> unit`
- `external new_block : int -> int -> t = "caml_obj_block"`
- `external dup : t -> t = "caml_obj_dup"`
- `external truncate : t -> int -> unit = "caml_obj_truncate"`
- `external add_offset : t -> int -> t = "caml_obj_add_offset"`
- `val lazy_tag : int`
- `val closure_tag : int`
- `val object_tag : int`
- `val infix_tag : int`
- `...`

Key type definitions include `type t`.

Representative type/module entries:
- `type t`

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
