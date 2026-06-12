# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.11/nativeint.mli

## Purpose
This file captures the OCaml 3.11 public interface for `nativeint` inside `stdcompat`. Its role is to pin standard-library compatibility signatures so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `zero`, `one`, `minus_one`, `neg`, `add`, `sub`, `mul`, `div`, `rem`, `succ`, .... The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val zero : nativeint`
- `val one : nativeint`
- `val minus_one : nativeint`
- `external neg : nativeint -> nativeint = "%nativeint_neg"`
- `external add : nativeint -> nativeint -> nativeint = "%nativeint_add"`
- `external sub : nativeint -> nativeint -> nativeint = "%nativeint_sub"`
- `external mul : nativeint -> nativeint -> nativeint = "%nativeint_mul"`
- `external div : nativeint -> nativeint -> nativeint = "%nativeint_div"`
- `external rem : nativeint -> nativeint -> nativeint = "%nativeint_mod"`
- `val succ : nativeint -> nativeint`
- `val pred : nativeint -> nativeint`
- `val abs : nativeint -> nativeint`
- `val size : int`
- `val max_int : nativeint`
- `val min_int : nativeint`
- `external logand : nativeint -> nativeint -> nativeint = "%nativeint_and"`
- `external logor : nativeint -> nativeint -> nativeint = "%nativeint_or"`
- `external logxor : nativeint -> nativeint -> nativeint = "%nativeint_xor"`
- `val lognot : nativeint -> nativeint`
- `external shift_left : nativeint -> int -> nativeint = "%nativeint_lsl"`
- `...`

Key type definitions include `type t`.

Representative type/module entries:
- `type t = nativeint`

## Control Flow
This `.mli` exposes no implementation bodies, so control flow is inferred from the signatures: callers pass values into pure traversals, mutating updates, or query functions, and implementations are expected to apply those operations over the module's abstract or built-in data structures.

## Dependencies
No explicit capitalized module references appear in the interface text; dependencies are mostly built-in types and runtime conventions.

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls. `external` declarations indicate ABI-level integration with OCaml runtime primitives or C stubs.

## Risks
Key risks include the surface depends on runtime primitives, so behavior can differ across compiler versions or runtime configurations.

## Test/Build Signals
The path under `interfaces/3.11` is itself a build signal: this file is meant to mirror the OCaml 3.11 signature surface for `stdcompat`. Successful builds require the expected runtime primitive names and calling conventions to remain available. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
