# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.00/filename.mli

## Purpose
This file captures the OCaml 4.00 public interface for `filename` inside `stdcompat`. Its role is to pin runtime I/O and process-facing primitives so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `current_dir_name`, `parent_dir_name`, `dir_sep`, `concat`, `is_relative`, `is_implicit`, `check_suffix`, `chop_suffix`, `chop_extension`, `basename`, .... The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val current_dir_name : string`
- `val parent_dir_name : string`
- `val dir_sep : string`
- `val concat : string -> string -> string`
- `val is_relative : string -> bool`
- `val is_implicit : string -> bool`
- `val check_suffix : string -> string -> bool`
- `val chop_suffix : string -> string -> string`
- `val chop_extension : string -> string`
- `val basename : string -> string`
- `val dirname : string -> string`
- `val temp_file : ?temp_dir:string -> string -> string -> string`
- `val open_temp_file : ?mode:open_flag list -> ?temp_dir:string -> string -> string -> (string * out_channel)`
- `val get_temp_dir_name : unit -> string`
- `val set_temp_dir_name : string -> unit`
- `val temp_dir_name : string`
- `val quote : string -> string`

The interface is almost entirely a flat value surface, so the main data contracts are implicit in argument and return types.

Representative type/module entries:
- The surface is mostly value-oriented and does not declare notable top-level types beyond built-ins.

## Control Flow
This `.mli` exposes no implementation bodies, so control flow is inferred from the signatures: callers pass values into pure traversals, mutating updates, or query functions, and implementations are expected to apply those operations over the module's abstract or built-in data structures.

## Dependencies
No explicit capitalized module references appear in the interface text; dependencies are mostly built-in types and runtime conventions.

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls.

## Risks
Key risks include the main risk is signature drift: any mismatch between this compatibility interface and the targeted compiler release will surface as compile-time or subtle runtime breakage.

## Test/Build Signals
The path under `interfaces/4.00` is itself a build signal: this file is meant to mirror the OCaml 4.00 signature surface for `stdcompat`. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
