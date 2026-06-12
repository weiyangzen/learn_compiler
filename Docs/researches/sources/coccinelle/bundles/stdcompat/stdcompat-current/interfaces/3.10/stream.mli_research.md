# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.10/stream.mli

## Purpose
This file captures the OCaml 3.10 public interface for `stream` inside `stdcompat`. Its role is to pin runtime I/O and process-facing primitives so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `from`, `of_list`, `of_string`, `of_channel`, `iter`, `next`, `empty`, `peek`, `junk`, `count`, .... The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val from : (int -> 'a option) -> 'a t`
- `val of_list : 'a list -> 'a t`
- `val of_string : string -> char t`
- `val of_channel : in_channel -> char t`
- `val iter : ('a -> unit) -> 'a t -> unit`
- `val next : 'a t -> 'a`
- `val empty : 'a t -> unit`
- `val peek : 'a t -> 'a option`
- `val junk : 'a t -> unit`
- `val count : 'a t -> int`
- `val npeek : int -> 'a t -> 'a list`
- `val iapp : 'a t -> 'a t -> 'a t`
- `val icons : 'a -> 'a t -> 'a t`
- `val ising : 'a -> 'a t`
- `val lapp : (unit -> 'a t) -> 'a t -> 'a t`
- `val lcons : (unit -> 'a) -> 'a t -> 'a t`
- `val lsing : (unit -> 'a) -> 'a t`
- `val sempty : 'a t`
- `val slazy : (unit -> 'a t) -> 'a t`
- `val dump : ('a -> unit) -> 'a t -> unit`

Key type definitions include `type 'a t`; exception contracts such as `Failure`, `Error`.

Representative type/module entries:
- `type 'a t`
- `exception Failure`
- `exception Error of string`

## Control Flow
The main execution path is incremental consumption of tokens or stream items. State advances through parser/lexer buffers or lazy stream nodes, with exceptional exits used to signal parse failure, empty streams, or generated parser termination.

## Dependencies
No explicit capitalized module references appear in the interface text; dependencies are mostly built-in types and runtime conventions.

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls.

## Risks
Key risks include multiple APIs signal failure by exception, so wrappers must preserve raising behavior and edge-case messages; stateful parser/formatter entry points are sensitive to malformed inputs, partial buffers, and callback side effects.

## Test/Build Signals
The path under `interfaces/3.10` is itself a build signal: this file is meant to mirror the OCaml 3.10 signature surface for `stdcompat`. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
