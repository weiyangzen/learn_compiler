# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.11/sort.mli

## Purpose
This file captures the OCaml 3.11 public interface for `sort` inside `stdcompat`. Its role is to pin standard-library compatibility signatures so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `list`, `array`, `merge`. The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val list : ('a -> 'a -> bool) -> 'a list -> 'a list`
- `val array : ('a -> 'a -> bool) -> 'a array -> unit`
- `val merge : ('a -> 'a -> bool) -> 'a list -> 'a list -> 'a list`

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
The path under `interfaces/3.11` is itself a build signal: this file is meant to mirror the OCaml 3.11 signature surface for `stdcompat`. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
