# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.09/scanf.mli
## Purpose
Typed scanning interface for parsing formatted input from channels, strings, and explicit scan buffers.

## Important APIs/Data Structures
notable functions: `bscanf`, `fscanf`, `sscanf`, `scanf`, `kscanf`, `bscanf_format`, `sscanf_format` exceptions: `Scan_failure`

## Control Flow
Scanning flows from `Scanning.from_*` constructors into `bscanf`/`fscanf`/`sscanf`/`scanf`, with `kscanf` and later format-level helpers exposing continuation-based failure recovery and format introspection. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on `in_channel`, `Scanning.scanbuf`.

## Integration Points
This file sits under the versioned `interfaces/3.09` snapshot tree, so its direct role is to preserve the public surface of `scanf` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
Format-driven parsing is brittle around malformed input, and later additions like `name_of_input`, `bscanf_format`, and `format_from_string` need careful version gating. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. Compared with `3.08`, `3.09` changes the surface: added values: `bscanf_format`, `sscanf_format`. Later `3.10` drift: added values: `format_from_string`.
