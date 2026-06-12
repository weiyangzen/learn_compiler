# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.00/weak.mli

## Purpose
This file captures the OCaml 4.00 public interface for `weak` inside `stdcompat`. Its role is to pin standard-library compatibility signatures so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `create`, `length`, `set`, `get`, `get_copy`, `check`, `fill`, `blit`. The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val create : int -> 'a t`
- `val length : 'a t -> int`
- `val set : 'a t -> int -> 'a option -> unit`
- `val get : 'a t -> int -> 'a option`
- `val get_copy : 'a t -> int -> 'a option`
- `val check : 'a t -> int -> bool`
- `val fill : 'a t -> int -> int -> 'a option -> unit`
- `val blit : 'a t -> int -> 'a t -> int -> int -> unit`

Key type definitions include `type 'a t`; nested module or functor surfaces such as `type`, `Make`.

Representative type/module entries:
- `type 'a t`
- `module type S  = sig type data type t val create : int -> t val clear : t -> unit val merge : t -> data -> data val add : t -> data -> unit val remove : t -> data -> unit val find : t -> data -> data val find_all : t -> data -> data list val mem : t -> data -> bool val iter : (data -> unit) -> t -> unit val fold : (data -> 'a -> 'a) -> t -> 'a -> 'a val count : t -> int val stats : t -> (int * int * int * int * int * int) end`
- `module Make :`

## Control Flow
Control flow is mostly indirect: callers supply comparison, hashing, formatting, scanning, or tokenization callbacks to a functor or higher-order API, receive a specialized module or result, and then drive operations through the returned abstract type. The interface itself is declarative but clearly establishes callback-oriented execution paths.

## Dependencies
`H`, `Hashtbl`

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls. Type references show direct coupling to `H`, `Hashtbl`. Nested module types and functors make this interface a construction point for downstream compatibility wrappers.

## Risks
Key risks include several operations expose unsafe, low-level, or GC-sensitive semantics that are easy to misuse from compatibility code; functorized abstractions rely on user-supplied ordering or hashing laws, and incorrect implementations can silently corrupt container invariants.

## Test/Build Signals
The path under `interfaces/4.00` is itself a build signal: this file is meant to mirror the OCaml 4.00 signature surface for `stdcompat`. Compilation against representative functor instantiations is a useful smoke test because it exercises abstract type exposure and callback arity. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
