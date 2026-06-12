# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.07/int64.mli
## Purpose
64-bit integer arithmetic and conversion snapshot covering numeric operations, interop with `int32`/`nativeint`, and float bit reinterpretation.

## Important APIs/Data Structures
notable functions: `zero`, `one`, `minus_one`, `neg`, `add`, `sub`, `mul`, `div`, `rem`, `succ`, `pred`, `abs` named types: `t`

## Control Flow
Like `Int32`, flow is pure and boundary-focused: compute, convert, then serialize or format. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on runtime primitive `%int64_neg`, runtime primitive `%int64_add`, runtime primitive `%int64_sub`, runtime primitive `%int64_mul`, runtime primitive `%int64_div`, runtime primitive `%int64_mod`, runtime primitive `%int64_and`, runtime primitive `%int64_or`.

## Integration Points
This file sits under the versioned `interfaces/3.07` snapshot tree, so its direct role is to preserve the public surface of `int64` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
Overflow and conversion semantics are the main behavioral edge cases, with additional compatibility risk around primitive-name churn. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. This is the earliest listed snapshot for the module in this work item, so later versions are the main drift reference. Later `3.08` drift: runtime primitive rebinding: `of_float` `int64_of_float` -> `caml_int64_of_float`, `to_float` `int64_to_float` -> `caml_int64_to_float`, `of_string` `int64_of_string` -> `caml_int64_of_string`, `bits_of_float` `int64_bits_of_float` -> `caml_int64_bits_of_float`, `float_of_bits` `int64_float_of_bits` -> `caml_int64_float_of_bits`.
