# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.12/int32.mli

## Purpose
This file captures the OCaml 3.12 public interface for `int32` inside `stdcompat`. Its role is to pin standard-library compatibility signatures so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `zero`, `one`, `minus_one`, `neg`, `add`, `sub`, `mul`, `div`, `rem`, `succ`, .... The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val zero : int32`
- `val one : int32`
- `val minus_one : int32`
- `external neg : int32 -> int32 = "%int32_neg"`
- `external add : int32 -> int32 -> int32 = "%int32_add"`
- `external sub : int32 -> int32 -> int32 = "%int32_sub"`
- `external mul : int32 -> int32 -> int32 = "%int32_mul"`
- `external div : int32 -> int32 -> int32 = "%int32_div"`
- `external rem : int32 -> int32 -> int32 = "%int32_mod"`
- `val succ : int32 -> int32`
- `val pred : int32 -> int32`
- `val abs : int32 -> int32`
- `val max_int : int32`
- `val min_int : int32`
- `external logand : int32 -> int32 -> int32 = "%int32_and"`
- `external logor : int32 -> int32 -> int32 = "%int32_or"`
- `external logxor : int32 -> int32 -> int32 = "%int32_xor"`
- `val lognot : int32 -> int32`
- `external shift_left : int32 -> int -> int32 = "%int32_lsl"`
- `external shift_right : int32 -> int -> int32 = "%int32_asr"`
- `...`

Key type definitions include `type t`.

Representative type/module entries:
- `type t = int32`

## Control Flow
This `.mli` exposes no implementation bodies, so control flow is inferred from the signatures: callers pass values into pure traversals, mutating updates, or query functions, and implementations are expected to apply those operations over the module's abstract or built-in data structures.

## Dependencies
No explicit capitalized module references appear in the interface text; dependencies are mostly built-in types and runtime conventions.

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls. `external` declarations indicate ABI-level integration with OCaml runtime primitives or C stubs.

## Risks
Key risks include the surface depends on runtime primitives, so behavior can differ across compiler versions or runtime configurations.

## Test/Build Signals
The path under `interfaces/3.12` is itself a build signal: this file is meant to mirror the OCaml 3.12 signature surface for `stdcompat`. Successful builds require the expected runtime primitive names and calling conventions to remain available. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
