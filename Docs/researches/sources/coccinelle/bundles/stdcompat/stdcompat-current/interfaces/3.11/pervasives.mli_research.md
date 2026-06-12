# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.11/pervasives.mli

## Purpose
This file captures the OCaml 3.11 public interface for `pervasives` inside `stdcompat`. Its role is to pin formatted I/O and typed format-string compatibility so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `raise`, `invalid_arg`, `failwith`, `(=)`, `(<>)`, `(<)`, `(>)`, `(<=)`, `(>=)`, `compare`, .... The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `external raise : exn -> 'a = "%raise"`
- `val invalid_arg : string -> 'a`
- `val failwith : string -> 'a`
- `external (=) : 'a -> 'a -> bool = "%equal"`
- `external (<>) : 'a -> 'a -> bool = "%notequal"`
- `external (<) : 'a -> 'a -> bool = "%lessthan"`
- `external (>) : 'a -> 'a -> bool = "%greaterthan"`
- `external (<=) : 'a -> 'a -> bool = "%lessequal"`
- `external (>=) : 'a -> 'a -> bool = "%greaterequal"`
- `external compare : 'a -> 'a -> int = "%compare"`
- `val min : 'a -> 'a -> 'a`
- `val max : 'a -> 'a -> 'a`
- `external (==) : 'a -> 'a -> bool = "%eq"`
- `external (!=) : 'a -> 'a -> bool = "%noteq"`
- `external not : bool -> bool = "%boolnot"`
- `external (&&) : bool -> bool -> bool = "%sequand"`
- `external (&) : bool -> bool -> bool = "%sequand"`
- `external (||) : bool -> bool -> bool = "%sequor"`
- `external (or) : bool -> bool -> bool = "%sequor"`
- `external (~-) : int -> int = "%negint"`
- `...`

Key type definitions include `type fpclass`, `type in_channel`, `type out_channel`, `type open_flag`, `type 'a ref`, `type ('a, 'b, 'c, 'd) format4`, `type ('a, 'b, 'c) format`; exception contracts such as `Exit`; nested module or functor surfaces such as `LargeFile`.

Representative type/module entries:
- `type fpclass = | FP_normal | FP_subnormal | FP_zero | FP_infinite | FP_nan`
- `type in_channel`
- `type out_channel`
- `type open_flag = | Open_rdonly | Open_wronly | Open_append | Open_creat | Open_trunc | Open_excl | Open_binary | Open_text | Open_nonblock`
- `type 'a ref = { mutable contents: 'a }`
- `type ('a, 'b, 'c, 'd) format4 = ('a, 'b, 'c, 'c, 'c, 'd) format6`
- `type ('a, 'b, 'c) format = ('a, 'b, 'c, 'c) format4`
- `exception Exit`
- `module LargeFile :`

## Control Flow
This `.mli` exposes no implementation bodies, so control flow is inferred from the signatures: callers pass values into pure traversals, mutating updates, or query functions, and implementations are expected to apply those operations over the module's abstract or built-in data structures.

## Dependencies
No explicit capitalized module references appear in the interface text; dependencies are mostly built-in types and runtime conventions.

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls. Nested module types and functors make this interface a construction point for downstream compatibility wrappers. `external` declarations indicate ABI-level integration with OCaml runtime primitives or C stubs.

## Risks
Key risks include the surface depends on runtime primitives, so behavior can differ across compiler versions or runtime configurations; multiple APIs signal failure by exception, so wrappers must preserve raising behavior and edge-case messages.

## Test/Build Signals
The path under `interfaces/3.11` is itself a build signal: this file is meant to mirror the OCaml 3.11 signature surface for `stdcompat`. Successful builds require the expected runtime primitive names and calling conventions to remain available. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
