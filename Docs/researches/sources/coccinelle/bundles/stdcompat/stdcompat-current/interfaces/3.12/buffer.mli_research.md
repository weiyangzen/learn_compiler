# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.12/buffer.mli

## Purpose
This file captures the OCaml 3.12 public interface for `buffer` inside `stdcompat`. Its role is to pin runtime I/O and process-facing primitives so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `create`, `contents`, `sub`, `blit`, `nth`, `length`, `clear`, `reset`, `add_char`, `add_string`, .... The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val create : int -> t`
- `val contents : t -> string`
- `val sub : t -> int -> int -> string`
- `val blit : t -> int -> string -> int -> int -> unit`
- `val nth : t -> int -> char`
- `val length : t -> int`
- `val clear : t -> unit`
- `val reset : t -> unit`
- `val add_char : t -> char -> unit`
- `val add_string : t -> string -> unit`
- `val add_substring : t -> string -> int -> int -> unit`
- `val add_substitute : t -> (string -> string) -> string -> unit`
- `val add_buffer : t -> t -> unit`
- `val add_channel : t -> in_channel -> int -> unit`
- `val output_buffer : out_channel -> t -> unit`

Key type definitions include `type t`.

Representative type/module entries:
- `type t`

## Control Flow
This `.mli` exposes no implementation bodies, so control flow is inferred from the signatures: callers pass values into pure traversals, mutating updates, or query functions, and implementations are expected to apply those operations over the module's abstract or built-in data structures.

## Dependencies
No explicit capitalized module references appear in the interface text; dependencies are mostly built-in types and runtime conventions.

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls.

## Risks
Key risks include indexing and empty-structure operations likely raise on invalid bounds or missing elements, so callers need defensive checks.

## Test/Build Signals
The path under `interfaces/3.12` is itself a build signal: this file is meant to mirror the OCaml 3.12 signature surface for `stdcompat`. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
