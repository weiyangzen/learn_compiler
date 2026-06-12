# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.01/digest.mli

## Purpose
This file captures the OCaml 4.01 public interface for `digest` inside `stdcompat`. Its role is to pin runtime I/O and process-facing primitives so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `compare`, `string`, `substring`, `channel`, `file`, `output`, `input`, `to_hex`, `from_hex`. The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val compare : t -> t -> int`
- `val string : string -> t`
- `val substring : string -> int -> int -> t`
- `external channel : in_channel -> int -> t = "caml_md5_chan"`
- `val file : string -> t`
- `val output : out_channel -> t -> unit`
- `val input : in_channel -> t`
- `val to_hex : t -> string`
- `val from_hex : string -> t`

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
Key risks include the surface depends on runtime primitives, so behavior can differ across compiler versions or runtime configurations.

## Test/Build Signals
The path under `interfaces/4.01` is itself a build signal: this file is meant to mirror the OCaml 4.01 signature surface for `stdcompat`. Successful builds require the expected runtime primitive names and calling conventions to remain available. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
