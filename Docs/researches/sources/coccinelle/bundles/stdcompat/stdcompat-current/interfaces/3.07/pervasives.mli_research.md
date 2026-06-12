# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.07/pervasives.mli
## Purpose
Large snapshot of the historical pre-Stdlib surface, collecting operators, numerics, strings, channels, references, formatting types, and file/process primitives.

## Important APIs/Data Structures
notable functions: `raise`, `invalid_arg`, `failwith`, `(=)`, `(<>)`, `(<)`, `(>)`, `(<=)`, `(>=)`, `compare`, `min`, `max` named types: `fpclass`, `in_channel`, `out_channel`, `open_flag` exceptions: `Exit`

## Control Flow
There is no single algorithmic flow; instead this file defines the ambient runtime contract used pervasively by older OCaml code. Consumers sequence I/O, numeric conversions, formatting, references, and exception utilities through these declarations. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on `out_channel`, `in_channel`, runtime primitive `%raise`, runtime primitive `%equal`, runtime primitive `%notequal`, runtime primitive `%lessthan`, runtime primitive `%greaterthan`, runtime primitive `%lessequal`, runtime primitive `%greaterequal`, runtime primitive `%compare`.

## Integration Points
This file sits under the versioned `interfaces/3.07` snapshot tree, so its direct role is to preserve the public surface of `pervasives` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
This is a high-risk compatibility surface because it mixes primitive bindings, abstract runtime types, and historical aliases. Even small signature changes or primitive renames propagate widely. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. This is the earliest listed snapshot for the module in this work item, so later versions are the main drift reference. Later `3.08` drift: runtime primitive rebinding: `( ** )` `power_float` -> `caml_power_float`, `sqrt` `sqrt_float` -> `caml_sqrt_float`, `exp` `exp_float` -> `caml_exp_float`, `log` `log_float` -> `caml_log_float`, `log10` `log10_float` -> `caml_log10_float`.
