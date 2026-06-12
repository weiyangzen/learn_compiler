# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.12/array.mli

## Purpose
This file captures the OCaml 3.12 public interface for `array` inside `stdcompat`. Its role is to pin core collection and sequence operations so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `length`, `get`, `set`, `make`, `create`, `init`, `make_matrix`, `create_matrix`, `append`, `concat`, .... The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `external length : 'a array -> int = "%array_length"`
- `external get : 'a array -> int -> 'a = "%array_safe_get"`
- `external set : 'a array -> int -> 'a -> unit = "%array_safe_set"`
- `external make : int -> 'a -> 'a array = "caml_make_vect"`
- `external create : int -> 'a -> 'a array = "caml_make_vect"`
- `val init : int -> (int -> 'a) -> 'a array`
- `val make_matrix : int -> int -> 'a -> 'a array array`
- `val create_matrix : int -> int -> 'a -> 'a array array`
- `val append : 'a array -> 'a array -> 'a array`
- `val concat : 'a array list -> 'a array`
- `val sub : 'a array -> int -> int -> 'a array`
- `val copy : 'a array -> 'a array`
- `val fill : 'a array -> int -> int -> 'a -> unit`
- `val blit : 'a array -> int -> 'a array -> int -> int -> unit`
- `val to_list : 'a array -> 'a list`
- `val of_list : 'a list -> 'a array`
- `val iter : ('a -> unit) -> 'a array -> unit`
- `val map : ('a -> 'b) -> 'a array -> 'b array`
- `val iteri : (int -> 'a -> unit) -> 'a array -> unit`
- `val mapi : (int -> 'a -> 'b) -> 'a array -> 'b array`
- `...`

The interface is almost entirely a flat value surface, so the main data contracts are implicit in argument and return types.

Representative type/module entries:
- The surface is mostly value-oriented and does not declare notable top-level types beyond built-ins.

## Control Flow
This `.mli` exposes no implementation bodies, so control flow is inferred from the signatures: callers pass values into pure traversals, mutating updates, or query functions, and implementations are expected to apply those operations over the module's abstract or built-in data structures.

## Dependencies
No explicit capitalized module references appear in the interface text; dependencies are mostly built-in types and runtime conventions.

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls. `external` declarations indicate ABI-level integration with OCaml runtime primitives or C stubs.

## Risks
Key risks include the surface depends on runtime primitives, so behavior can differ across compiler versions or runtime configurations; indexing and empty-structure operations likely raise on invalid bounds or missing elements, so callers need defensive checks.

## Test/Build Signals
The path under `interfaces/3.12` is itself a build signal: this file is meant to mirror the OCaml 3.12 signature surface for `stdcompat`. Successful builds require the expected runtime primitive names and calling conventions to remain available. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
