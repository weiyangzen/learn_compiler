# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.10/random.mli

## Purpose
This file captures the OCaml 3.10 public interface for `random` inside `stdcompat`. Its role is to pin standard-library compatibility signatures so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `init`, `full_init`, `self_init`, `bits`, `int`, `int32`, `nativeint`, `int64`, `float`, `bool`, .... The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val init : int -> unit`
- `val full_init : int array -> unit`
- `val self_init : unit -> unit`
- `val bits : unit -> int`
- `val int : int -> int`
- `val int32 : Int32.t -> Int32.t`
- `val nativeint : Nativeint.t -> Nativeint.t`
- `val int64 : Int64.t -> Int64.t`
- `val float : float -> float`
- `val bool : unit -> bool`
- `val get_state : unit -> State.t`
- `val set_state : State.t -> unit`

nested module or functor surfaces such as `State`.

Representative type/module entries:
- `module State :`

## Control Flow
Most functions are direct runtime hooks rather than algorithmic pipelines in this file. Callers invoke primitives, the OCaml runtime performs the underlying effect, and control either returns normally or raises documented exceptions for invalid state.

## Dependencies
`Int32`, `Int64`, `Nativeint`, `State`

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls. Type references show direct coupling to `Int32`, `Int64`, `Nativeint`, `State`. Nested module types and functors make this interface a construction point for downstream compatibility wrappers.

## Risks
Key risks include the main risk is signature drift: any mismatch between this compatibility interface and the targeted compiler release will surface as compile-time or subtle runtime breakage.

## Test/Build Signals
The path under `interfaces/3.10` is itself a build signal: this file is meant to mirror the OCaml 3.10 signature surface for `stdcompat`. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
