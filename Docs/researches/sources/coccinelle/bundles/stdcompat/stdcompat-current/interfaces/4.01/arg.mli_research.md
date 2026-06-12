# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.01/arg.mli

## Purpose
This file captures the OCaml 4.01 public interface for `arg` inside `stdcompat`. Its role is to pin standard-library compatibility signatures so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `parse`, `parse_dynamic`, `parse_argv`, `parse_argv_dynamic`, `usage`, `usage_string`, `align`, `current`. The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val parse : (key * spec * doc) list -> anon_fun -> usage_msg -> unit`
- `val parse_dynamic : (string * spec * string) list ref -> anon_fun -> string -> unit`
- `val parse_argv : ?current:int ref -> string array -> (key * spec * doc) list -> anon_fun -> usage_msg -> unit`
- `val parse_argv_dynamic : ?current:int ref -> string array -> (string * spec * string) list ref -> anon_fun -> string -> unit`
- `val usage : (key * spec * doc) list -> usage_msg -> unit`
- `val usage_string : (key * spec * doc) list -> usage_msg -> string`
- `val align : (key * spec * doc) list -> (key * spec * doc) list`
- `val current : int ref`

Key type definitions include `type spec`, `type key`, `type doc`, `type usage_msg`, `type anon_fun`; exception contracts such as `Help`, `Bad`.

Representative type/module entries:
- `type spec = | Unit of (unit -> unit) | Bool of (bool -> unit) | Set of bool ref | Clear of bool ref | String of (string -> unit) | Set_string of string ref | Int of (int -> unit) | Set_int of int ref | Float of (float -> unit) | Set_float of float ref | Tuple of spec list | Symbol of string list * (string -> unit) | Rest of (string -> unit)`
- `type key = string`
- `type doc = string`
- `type usage_msg = string`
- `type anon_fun = string -> unit`
- `exception Help of string`
- `exception Bad of string`

## Control Flow
This `.mli` exposes no implementation bodies, so control flow is inferred from the signatures: callers pass values into pure traversals, mutating updates, or query functions, and implementations are expected to apply those operations over the module's abstract or built-in data structures.

## Dependencies
No explicit capitalized module references appear in the interface text; dependencies are mostly built-in types and runtime conventions.

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls.

## Risks
Key risks include multiple APIs signal failure by exception, so wrappers must preserve raising behavior and edge-case messages.

## Test/Build Signals
The path under `interfaces/4.01` is itself a build signal: this file is meant to mirror the OCaml 4.01 signature surface for `stdcompat`. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
