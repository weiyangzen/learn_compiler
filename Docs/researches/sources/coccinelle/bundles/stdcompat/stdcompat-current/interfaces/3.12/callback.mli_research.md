# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.12/callback.mli

## Purpose
This file captures the OCaml 3.12 public interface for `callback` inside `stdcompat`. Its role is to pin standard-library compatibility signatures so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `register`, `register_exception`. The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val register : string -> 'a -> unit`
- `val register_exception : string -> exn -> unit`

The interface is almost entirely a flat value surface, so the main data contracts are implicit in argument and return types.

Representative type/module entries:
- The surface is mostly value-oriented and does not declare notable top-level types beyond built-ins.

## Control Flow
Most functions are direct runtime hooks rather than algorithmic pipelines in this file. Callers invoke primitives, the OCaml runtime performs the underlying effect, and control either returns normally or raises documented exceptions for invalid state.

## Dependencies
No explicit capitalized module references appear in the interface text; dependencies are mostly built-in types and runtime conventions.

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls.

## Risks
Key risks include several operations expose unsafe, low-level, or GC-sensitive semantics that are easy to misuse from compatibility code; multiple APIs signal failure by exception, so wrappers must preserve raising behavior and edge-case messages.

## Test/Build Signals
The path under `interfaces/3.12` is itself a build signal: this file is meant to mirror the OCaml 3.12 signature surface for `stdcompat`. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
