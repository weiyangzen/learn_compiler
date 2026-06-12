# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.09/nativeint.mli
## Purpose
Machine-word-sized integer arithmetic and conversion snapshot.

## Important APIs/Data Structures
notable functions: `zero`, `one`, `minus_one`, `neg`, `add`, `sub`, `mul`, `div`, `rem`, `succ`, `pred`, `abs` named types: `t`

## Control Flow
The flow matches the fixed-width integer modules: pure arithmetic and shifts inside the type, then conversions to or from strings, floats, and other integer widths. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on runtime primitive `%nativeint_neg`, runtime primitive `%nativeint_add`, runtime primitive `%nativeint_sub`, runtime primitive `%nativeint_mul`, runtime primitive `%nativeint_div`, runtime primitive `%nativeint_mod`, runtime primitive `%nativeint_and`, runtime primitive `%nativeint_or`.

## Integration Points
This file sits under the versioned `interfaces/3.09` snapshot tree, so its direct role is to preserve the public surface of `nativeint` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
Semantics depend on host word size, so cross-platform reproducibility is weaker than `Int32` or `Int64`. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. Within the listed snapshots, `3.09` is text-identical to `3.08` for this module, which is a strong stability signal. No later drift is visible inside the listed version slice for this module.
