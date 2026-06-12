# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.12/oo.mli

## Purpose
This file captures the OCaml 3.12 public interface for `oo` inside `stdcompat`. Its role is to pin standard-library compatibility signatures so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `copy`, `id`, `new_method`, `public_method_label`. The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val copy : (< .. >  as 'a) -> 'a`
- `external id : < .. >  -> int = "%field1"`
- `val new_method : string -> CamlinternalOO.tag`
- `val public_method_label : string -> CamlinternalOO.tag`

The interface is almost entirely a flat value surface, so the main data contracts are implicit in argument and return types.

Representative type/module entries:
- The surface is mostly value-oriented and does not declare notable top-level types beyond built-ins.

## Control Flow
Most functions are direct runtime hooks rather than algorithmic pipelines in this file. Callers invoke primitives, the OCaml runtime performs the underlying effect, and control either returns normally or raises documented exceptions for invalid state.

## Dependencies
`CamlinternalOO`

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls. Type references show direct coupling to `CamlinternalOO`. `external` declarations indicate ABI-level integration with OCaml runtime primitives or C stubs.

## Risks
Key risks include the surface depends on runtime primitives, so behavior can differ across compiler versions or runtime configurations; several operations expose unsafe, low-level, or GC-sensitive semantics that are easy to misuse from compatibility code.

## Test/Build Signals
The path under `interfaces/3.12` is itself a build signal: this file is meant to mirror the OCaml 3.12 signature surface for `stdcompat`. Successful builds require the expected runtime primitive names and calling conventions to remain available. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
