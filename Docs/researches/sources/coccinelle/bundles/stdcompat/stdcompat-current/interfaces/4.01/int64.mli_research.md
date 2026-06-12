# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.01/int64.mli

## Purpose
This file captures the OCaml 4.01 public interface for `int64` inside `stdcompat`. Its role is to pin standard-library compatibility signatures so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `zero`, `one`, `minus_one`, `neg`, `add`, `sub`, `mul`, `div`, `rem`, `succ`, .... The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val zero : int64`
- `val one : int64`
- `val minus_one : int64`
- `external neg : int64 -> int64 = "%int64_neg"`
- `external add : int64 -> int64 -> int64 = "%int64_add"`
- `external sub : int64 -> int64 -> int64 = "%int64_sub"`
- `external mul : int64 -> int64 -> int64 = "%int64_mul"`
- `external div : int64 -> int64 -> int64 = "%int64_div"`
- `external rem : int64 -> int64 -> int64 = "%int64_mod"`
- `val succ : int64 -> int64`
- `val pred : int64 -> int64`
- `val abs : int64 -> int64`
- `val max_int : int64`
- `val min_int : int64`
- `external logand : int64 -> int64 -> int64 = "%int64_and"`
- `external logor : int64 -> int64 -> int64 = "%int64_or"`
- `external logxor : int64 -> int64 -> int64 = "%int64_xor"`
- `val lognot : int64 -> int64`
- `external shift_left : int64 -> int -> int64 = "%int64_lsl"`
- `external shift_right : int64 -> int -> int64 = "%int64_asr"`
- `...`

Key type definitions include `type t`.

Representative type/module entries:
- `type t = int64`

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
