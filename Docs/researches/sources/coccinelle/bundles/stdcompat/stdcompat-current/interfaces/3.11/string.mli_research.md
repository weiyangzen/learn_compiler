# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.11/string.mli

## Purpose
This file captures the OCaml 3.11 public interface for `string` inside `stdcompat`. Its role is to pin core collection and sequence operations so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `length`, `get`, `set`, `create`, `make`, `copy`, `sub`, `fill`, `blit`, `concat`, .... The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `external length : string -> int = "%string_length"`
- `external get : string -> int -> char = "%string_safe_get"`
- `external set : string -> int -> char -> unit = "%string_safe_set"`
- `external create : int -> string = "caml_create_string"`
- `val make : int -> char -> string`
- `val copy : string -> string`
- `val sub : string -> int -> int -> string`
- `val fill : string -> int -> int -> char -> unit`
- `val blit : string -> int -> string -> int -> int -> unit`
- `val concat : string -> string list -> string`
- `val iter : (char -> unit) -> string -> unit`
- `val escaped : string -> string`
- `val index : string -> char -> int`
- `val rindex : string -> char -> int`
- `val index_from : string -> int -> char -> int`
- `val rindex_from : string -> int -> char -> int`
- `val contains : string -> char -> bool`
- `val contains_from : string -> int -> char -> bool`
- `val rcontains_from : string -> int -> char -> bool`
- `val uppercase : string -> string`
- `...`

Key type definitions include `type t`.

Representative type/module entries:
- `type t = string`

## Control Flow
This `.mli` exposes no implementation bodies, so control flow is inferred from the signatures: callers pass values into pure traversals, mutating updates, or query functions, and implementations are expected to apply those operations over the module's abstract or built-in data structures.

## Dependencies
No explicit capitalized module references appear in the interface text; dependencies are mostly built-in types and runtime conventions.

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls. `external` declarations indicate ABI-level integration with OCaml runtime primitives or C stubs.

## Risks
Key risks include the surface depends on runtime primitives, so behavior can differ across compiler versions or runtime configurations; indexing and empty-structure operations likely raise on invalid bounds or missing elements, so callers need defensive checks.

## Test/Build Signals
The path under `interfaces/3.11` is itself a build signal: this file is meant to mirror the OCaml 3.11 signature surface for `stdcompat`. Successful builds require the expected runtime primitive names and calling conventions to remain available. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
