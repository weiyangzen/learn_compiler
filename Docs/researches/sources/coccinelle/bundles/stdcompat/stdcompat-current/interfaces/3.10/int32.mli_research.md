# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.10/int32.mli
## Purpose
32-bit integer arithmetic and conversion snapshot, including bitwise operations, formatting, and float bit-casts in newer versions.

## Important APIs/Data Structures
notable functions: `zero`, `one`, `minus_one`, `neg`, `add`, `sub`, `mul`, `div`, `rem`, `succ`, `pred`, `abs` named types: `t`

## Control Flow
The API is functional and value-oriented: callers build `int32` values, transform them with arithmetic or shifts, then convert or format them at boundaries. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on runtime primitive `%int32_neg`, runtime primitive `%int32_add`, runtime primitive `%int32_sub`, runtime primitive `%int32_mul`, runtime primitive `%int32_div`, runtime primitive `%int32_mod`, runtime primitive `%int32_and`, runtime primitive `%int32_or`.

## Integration Points
This file sits under the versioned `interfaces/3.10` snapshot tree, so its direct role is to preserve the public surface of `int32` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
Truncation during conversions is a core risk, and later additions like `bits_of_float` / `float_of_bits` must be version-gated correctly. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. Within the listed snapshots, `3.10` is text-identical to `3.09` for this module, which is a strong stability signal. No later drift is visible inside the listed version slice for this module. No newer version is present in the listed work item, so this snapshot is the terminal comparison point here.
