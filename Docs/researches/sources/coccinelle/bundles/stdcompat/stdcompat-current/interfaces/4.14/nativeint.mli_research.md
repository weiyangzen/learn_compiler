# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/nativeint.mli

## Purpose
Defines machine-word-sized integer arithmetic, bitwise operators, conversions, and formatting helpers. This `nativeint` interface is the OCaml `4.14` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: `t`.
- Module and functor surface: none exposed at the signature level.
- Representative values/functions: `zero`, `one`, `minus_one`, `unsigned_div`, `unsigned_rem`, `succ`, `pred`, `abs`, `size`, `max_int`, `min_int`, `lognot`.
- Low-level externals: `neg`, `add`, `sub`, `mul`, `div`, `rem`, `logand`, `logor`.
- Exceptions and error signals: none exposed at the signature level.

## Control Flow
Most functions are direct value transformers: callers pass primitive values in, receive derived values or comparisons out, and compose them inline inside larger expressions.

## Dependencies
- Explicit module references in the signature: none exposed at the signature level.
- Runtime/compiler primitive bindings: `%nativeint_neg`, `%nativeint_add`, `%nativeint_sub`, `%nativeint_mul`, `%nativeint_div`, `%nativeint_mod`, `%nativeint_and`, `%nativeint_or`, `%nativeint_xor`, `%nativeint_lsl`, `%nativeint_asr`, `%nativeint_lsr`.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `4.14`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It underpins value-level logic in the rest of the standard library through conversions, comparisons, predicates, and arithmetic helpers. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- The main maintenance risk is API parity across compiler versions: even small renames, labeling changes, or added helpers alter how stdcompat must present this module.

## Test/Build Signals
- Signature inventory from this file: `1` type declarations, `0` module types, `0` modules/functors, `20` `val` items, `20` `external` bindings, `0` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `4.14` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
