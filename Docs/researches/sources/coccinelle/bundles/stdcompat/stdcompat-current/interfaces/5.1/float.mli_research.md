# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/5.1/float.mli

## Purpose
Defines floating-point constants, arithmetic helpers, predicates, conversions, and formatting-related support. This `float` interface is the OCaml `5.1` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: `fpclass`, `t`.
- Module and functor surface: `Array`, `ArrayLabels`.
- Representative values/functions: `zero`, `one`, `minus_one`, `succ`, `pred`, `infinity`, `neg_infinity`, `nan`, `signaling_nan`, `quiet_nan`, `pi`, `max_float`.
- Low-level externals: `neg`, `add`, `sub`, `mul`, `div`, `fma`, `rem`, `abs`.
- Exceptions and error signals: none exposed at the signature level.

## Control Flow
Most functions are direct value transformers: callers pass primitive values in, receive derived values or comparisons out, and compose them inline inside larger expressions.

## Dependencies
- Explicit module references in the signature: `Seq`.
- Runtime/compiler primitive bindings: `%negfloat`, `%addfloat`, `%subfloat`, `%mulfloat`, `%divfloat`, `caml_fma_float`, `caml_fma`, `caml_fmod_float`, `%absfloat`, `%floatofint`, `%intoffloat`, `caml_float_of_string`.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `5.1`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It underpins value-level logic in the rest of the standard library through conversions, comparisons, predicates, and arithmetic helpers. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- The main maintenance risk is API parity across compiler versions: even small renames, labeling changes, or added helpers alter how stdcompat must present this module.

## Test/Build Signals
- Signature inventory from this file: `2` type declarations, `0` module types, `2` modules/functors, `70` `val` items, `50` `external` bindings, `0` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `5.1` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
