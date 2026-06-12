# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.00/complex.mli

## Purpose
This file captures the OCaml 4.00 public interface for `complex` inside `stdcompat`. Its role is to pin standard-library compatibility signatures so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `zero`, `one`, `i`, `neg`, `conj`, `add`, `sub`, `mul`, `inv`, `div`, .... The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val zero : t`
- `val one : t`
- `val i : t`
- `val neg : t -> t`
- `val conj : t -> t`
- `val add : t -> t -> t`
- `val sub : t -> t -> t`
- `val mul : t -> t -> t`
- `val inv : t -> t`
- `val div : t -> t -> t`
- `val sqrt : t -> t`
- `val norm2 : t -> float`
- `val norm : t -> float`
- `val arg : t -> float`
- `val polar : float -> float -> t`
- `val exp : t -> t`
- `val log : t -> t`
- `val pow : t -> t -> t`

Key type definitions include `type t`.

Representative type/module entries:
- `type t = { re: float ; im: float }`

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
