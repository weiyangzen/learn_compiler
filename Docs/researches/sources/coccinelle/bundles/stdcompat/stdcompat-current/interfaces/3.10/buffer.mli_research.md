# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.10/buffer.mli
## Purpose
Snapshot of the extensible string buffer abstraction used for incremental text accumulation, mutation, and output.

## Important APIs/Data Structures
notable functions: `create`, `contents`, `sub`, `nth`, `length`, `clear`, `reset`, `add_char`, `add_string`, `add_substring`, `add_substitute`, `add_buffer` named types: `t`

## Control Flow
Operations grow and mutate an internal buffer over time. Typical flow is `create`, repeated `add_*`/`output_*` calls, then `contents` or newer random-access helpers such as `sub` and `nth` when the version exposes them. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on `out_channel`, `in_channel`.

## Integration Points
This file sits under the versioned `interfaces/3.10` snapshot tree, so its direct role is to preserve the public surface of `buffer` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
Callers can assume random-access helpers exist when they do not in earlier versions, and mutation-heavy usage can hide performance costs or invalid index usage. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. Within the listed snapshots, `3.10` is text-identical to `3.09` for this module, which is a strong stability signal. No later drift is visible inside the listed version slice for this module. No newer version is present in the listed work item, so this snapshot is the terminal comparison point here.
