# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.07/marshal.mli
## Purpose
Binary serialization interface for OCaml values, with flag-controlled output and size inspection.

## Important APIs/Data Structures
notable functions: `to_channel`, `to_string`, `to_buffer`, `from_channel`, `from_string`, `header_size`, `data_size`, `total_size` named types: `extern_flags`

## Control Flow
Callers choose an output medium (`to_channel`, `to_string`, `to_buffer`) or input medium (`from_channel`, `from_string`), optionally adjusting serialization flags to include sharing or closures. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on `out_channel`, `in_channel`.

## Integration Points
This file sits under the versioned `interfaces/3.07` snapshot tree, so its direct role is to preserve the public surface of `marshal` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
Marshalled values are version- and runtime-sensitive, and enabling closure serialization expands the trust boundary significantly. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. This is the earliest listed snapshot for the module in this work item, so later versions are the main drift reference. No later drift is visible inside the listed version slice for this module.
