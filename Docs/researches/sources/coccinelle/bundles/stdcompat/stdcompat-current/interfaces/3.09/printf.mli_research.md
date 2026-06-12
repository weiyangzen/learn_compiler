# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.09/printf.mli
## Purpose
Typed formatting interface for channel, buffer, and string printers, plus lower-level format-string scanners in later versions.

## Important APIs/Data Structures
notable functions: `fprintf`, `printf`, `eprintf`, `sprintf`, `bprintf`, `kfprintf`, `ksprintf`, `kprintf`, `index_of_int`, `scan_format`, `sub_format`, `summarize_format_type` named types: `index`

## Control Flow
High-level control flows through `fprintf`/`printf`/`sprintf`/`bprintf`; continuation-style functions (`kprintf`, then `kfprintf` and `ksprintf`) hand control back after formatting, while `scan_format` and related helpers inspect format strings structurally. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on `Buffer.t`, `out_channel`, `Obj.t`, runtime primitive `%identity`.

## Integration Points
This file sits under the versioned `interfaces/3.09` snapshot tree, so its direct role is to preserve the public surface of `printf` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
The advanced format-scanning surface grows across versions and is easy for compatibility layers to under- or over-expose. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. Compared with `3.08`, `3.09` changes the surface: added values: `kfprintf`, `ksprintf`, `index_of_int`, `sub_format`, `summarize_format_type`, `kapr`; new type aliases/records: `index`. Later `3.10` drift: added values: `ifprintf`, `kbprintf`; removed values: `index_of_int`, `scan_format`, `sub_format`, `summarize_format_type`, `kapr`; new nested modules: `CamlinternalPr`.
