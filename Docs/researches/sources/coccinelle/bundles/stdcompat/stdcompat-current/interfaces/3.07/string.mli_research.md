# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.07/string.mli
## Purpose
Historical mutable string API snapshot for indexed access, bulk mutation, searching, case mapping, and unsafe operations.

## Important APIs/Data Structures
notable functions: `length`, `get`, `set`, `create`, `make`, `copy`, `sub`, `fill`, `blit`, `concat`, `iter`, `escaped` named types: `t`

## Control Flow
Most flows are either construction-plus-mutation (`create`, `fill`, `blit`) or traversal/search. Unsafe helpers bypass checks for performance-sensitive callers. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on runtime primitive `%string_length`, runtime primitive `%string_safe_get`, runtime primitive `%string_safe_set`, runtime primitive `create_string`, runtime primitive `%string_unsafe_get`, runtime primitive `%string_unsafe_set`.

## Integration Points
This file sits under the versioned `interfaces/3.07` snapshot tree, so its direct role is to preserve the public surface of `string` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
This interface predates immutable-by-default string designs, so mutation assumptions and primitive-name changes are important compatibility concerns. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. This is the earliest listed snapshot for the module in this work item, so later versions are the main drift reference. Later `3.08` drift: runtime primitive rebinding: `create` `create_string` -> `caml_create_string`.
