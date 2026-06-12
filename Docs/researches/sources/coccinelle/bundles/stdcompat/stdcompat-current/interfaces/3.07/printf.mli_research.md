# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.07/printf.mli
## Purpose
Typed formatting interface for channel, buffer, and string printers, plus lower-level format-string scanners in later versions.

## Important APIs/Data Structures
notable functions: `fprintf`, `printf`, `eprintf`, `sprintf`, `bprintf`, `kprintf`, `scan_format`

## Control Flow
High-level control flows through `fprintf`/`printf`/`sprintf`/`bprintf`; continuation-style functions (`kprintf`, then `kfprintf` and `ksprintf`) hand control back after formatting, while `scan_format` and related helpers inspect format strings structurally. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on `Buffer.t`, `out_channel`.

## Integration Points
This file sits under the versioned `interfaces/3.07` snapshot tree, so its direct role is to preserve the public surface of `printf` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
The advanced format-scanning surface grows across versions and is easy for compatibility layers to under- or over-expose. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. This is the earliest listed snapshot for the module in this work item, so later versions are the main drift reference. Later `3.09` drift: added values: `kfprintf`, `ksprintf`, `index_of_int`, `sub_format`, `summarize_format_type`, `kapr`; new type aliases/records: `index`.
