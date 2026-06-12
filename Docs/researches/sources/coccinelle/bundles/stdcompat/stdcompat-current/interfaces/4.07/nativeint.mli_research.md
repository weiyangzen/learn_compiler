# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.07/nativeint.mli

## Purpose
This interface file declares native-width integer arithmetic, bitwise, shift, conversion, and formatting helpers. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Key types: `type t = nativeint`
- Representative exports: `val zero : nativeint`; `val one : nativeint`; `val minus_one : nativeint`; `external neg : nativeint -> nativeint = "%nativeint_neg"`; `external add : nativeint -> nativeint -> nativeint = "%nativeint_add"`; `external sub : nativeint -> nativeint -> nativeint = "%nativeint_sub"`; `external mul : nativeint -> nativeint -> nativeint = "%nativeint_mul"`; `external div : nativeint -> nativeint -> nativeint = "%nativeint_div"`

## Control Flow
- The module is mostly a flat collection of value-level helpers, so control flow lives in the caller: each function performs one transformation, comparison, conversion, or traversal and returns directly.
- Several operations are `external`, so their concrete execution path jumps straight into runtime primitives rather than OCaml code visible in this interface file.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.07` under `stdcompat-current`
- typed format-string values
- immutable string values
- OCaml runtime primitives or C stubs referenced by `external` declarations

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.07`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.
- Any implementation that satisfies this interface must preserve the runtime symbol contract named in the externals, which makes linker/runtime compatibility part of the integration boundary.

## Risks
- `external` bindings cross the OCaml/runtime boundary, so misuse can surface as runtime exceptions, platform-specific behavior, or invariants that the interface alone cannot enforce.
- Several operations are stateful or side-effecting, so ordering matters and tests should cover mutation, resource lifetimes, and interactions with shared global state.
- Typed formatting/scanning APIs are powerful but sensitive to mismatched format expectations, which tend to fail at runtime or through confusing type errors during integration.

## Test/Build Signals
- The file lives under `interfaces/4.07`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.07` API surface reproduced here.
- Because the interface declares runtime-backed externals, useful tests include compile/link coverage plus smoke tests that exercise the bound primitive on the target runtime.
