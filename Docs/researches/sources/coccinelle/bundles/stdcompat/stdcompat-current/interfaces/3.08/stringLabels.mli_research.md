# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.08/stringLabels.mli
## Purpose
Labeled counterpart to the historical String API, preserving mutable string behavior with keyworded slice and blit parameters.

## Important APIs/Data Structures
notable functions: `length`, `get`, `set`, `create`, `make`, `copy`, `sub`, `fill`, `blit`, `concat`, `iter`, `escaped` named types: `t`

## Control Flow
The data flow mirrors `String`: construct or mutate buffers, slice or search, and optionally use unsafe bulk operations. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on runtime primitive `%string_length`, runtime primitive `%string_safe_get`, runtime primitive `%string_safe_set`, runtime primitive `caml_create_string`, runtime primitive `%string_unsafe_get`, runtime primitive `%string_unsafe_set`.

## Integration Points
This file sits under the versioned `interfaces/3.08` snapshot tree, so its direct role is to preserve the public surface of `stringLabels` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
The same mutability hazards apply, plus later additions of `type t` and `compare` change how compatibility layers can alias or compare strings. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. Compared with `3.07`, `3.08` changes the surface: added values: `compare`; new type aliases/records: `t`; runtime primitive rebinding: `create` `create_string` -> `caml_create_string`. No later drift is visible inside the listed version slice for this module.
