# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.00/hashtbl.mli

## Purpose
This file captures the OCaml 4.00 public interface for `hashtbl` inside `stdcompat`. Its role is to pin pseudo-random generation primitives so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `create`, `clear`, `reset`, `copy`, `add`, `find`, `find_all`, `mem`, `remove`, `replace`, .... The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val create : ?random:bool -> int -> ('a, 'b) t`
- `val clear : ('a, 'b) t -> unit`
- `val reset : ('a, 'b) t -> unit`
- `val copy : ('a, 'b) t -> ('a, 'b) t`
- `val add : ('a, 'b) t -> 'a -> 'b -> unit`
- `val find : ('a, 'b) t -> 'a -> 'b`
- `val find_all : ('a, 'b) t -> 'a -> 'b list`
- `val mem : ('a, 'b) t -> 'a -> bool`
- `val remove : ('a, 'b) t -> 'a -> unit`
- `val replace : ('a, 'b) t -> 'a -> 'b -> unit`
- `val iter : ('a -> 'b -> unit) -> ('a, 'b) t -> unit`
- `val fold : ('a -> 'b -> 'c -> 'c) -> ('a, 'b) t -> 'c -> 'c`
- `val length : ('a, 'b) t -> int`
- `val randomize : unit -> unit`
- `val stats : ('a, 'b) t -> statistics`
- `val hash : 'a -> int`
- `val seeded_hash : int -> 'a -> int`
- `val hash_param : int -> int -> 'a -> int`
- `val seeded_hash_param : int -> int -> int -> 'a -> int`

Key type definitions include `type ('a, 'b) t`, `type statistics`; nested module or functor surfaces such as `type`, `type`, `Make`, `type`, `type`, `MakeSeeded`.

Representative type/module entries:
- `type ('a, 'b) t`
- `type statistics = { num_bindings: int ; num_buckets: int ; max_bucket_length: int ; bucket_histogram: int array }`
- `module type HashedType  = sig type t val equal : t -> t -> bool val hash : t -> int end`
- `module type S  = sig type key type 'a t val create : int -> 'a t val clear : 'a t -> unit val reset : 'a t -> unit val copy : 'a t -> 'a t val add : 'a t -> key -> 'a -> unit val remove : 'a t -> key -> unit val find : 'a t -> key -> 'a val find_all : 'a t -> key -> 'a list val replace : 'a t -> key -> 'a -> unit val mem : 'a t -> key -> bool val iter : (key -> 'a -> unit) -> 'a t -> unit val fold : (key -> 'a -> 'b -> 'b) -> 'a t -> 'b -> 'b val length : 'a t -> int val stats : 'a t -> statistics end`
- `module Make :`
- `module type SeededHashedType  = sig type t val equal : t -> t -> bool val hash : int -> t -> int end`
- `module type SeededS  = sig type key type 'a t val create : ?random:bool -> int -> 'a t val clear : 'a t -> unit val reset : 'a t -> unit val copy : 'a t -> 'a t val add : 'a t -> key -> 'a -> unit val remove : 'a t -> key -> unit val find : 'a t -> key -> 'a val find_all : 'a t -> key -> 'a list val replace : 'a t -> key -> 'a -> unit val mem : 'a t -> key -> bool val iter : (key -> 'a -> unit) -> 'a t -> unit val fold : (key -> 'a -> 'b -> 'b) -> 'a t -> 'b -> 'b val length : 'a t -> int val stats : 'a t -> statistics end`
- `module MakeSeeded :`

## Control Flow
Control flow is mostly indirect: callers supply comparison, hashing, formatting, scanning, or tokenization callbacks to a functor or higher-order API, receive a specialized module or result, and then drive operations through the returned abstract type. The interface itself is declarative but clearly establishes callback-oriented execution paths.

## Dependencies
`H`

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls. Type references show direct coupling to `H`. Nested module types and functors make this interface a construction point for downstream compatibility wrappers.

## Risks
Key risks include functorized abstractions rely on user-supplied ordering or hashing laws, and incorrect implementations can silently corrupt container invariants.

## Test/Build Signals
The path under `interfaces/4.00` is itself a build signal: this file is meant to mirror the OCaml 4.00 signature surface for `stdcompat`. Compilation against representative functor instantiations is a useful smoke test because it exercises abstract type exposure and callback arity. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
