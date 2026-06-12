# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.00/scanf.mli

## Purpose
This file captures the OCaml 4.00 public interface for `scanf` inside `stdcompat`. Its role is to pin formatted I/O and typed format-string compatibility so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `bscanf`, `fscanf`, `sscanf`, `scanf`, `kscanf`, `bscanf_format`, `sscanf_format`, `format_from_string`, `unescaped`. The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val bscanf : Scanning.in_channel -> ('a, 'b, 'c, 'd) scanner`
- `val fscanf : in_channel -> ('a, 'b, 'c, 'd) scanner`
- `val sscanf : string -> ('a, 'b, 'c, 'd) scanner`
- `val scanf : ('a, 'b, 'c, 'd) scanner`
- `val kscanf : Scanning.in_channel -> (Scanning.in_channel -> exn -> 'd) -> ('a, 'b, 'c, 'd) scanner`
- `val bscanf_format : Scanning.in_channel -> ('a, 'b, 'c, 'd, 'e, 'f) format6 -> (('a, 'b, 'c, 'd, 'e, 'f) format6 -> 'g) -> 'g`
- `val sscanf_format : string -> ('a, 'b, 'c, 'd, 'e, 'f) format6 -> (('a, 'b, 'c, 'd, 'e, 'f) format6 -> 'g) -> 'g`
- `val format_from_string : string -> ('a, 'b, 'c, 'd, 'e, 'f) format6 -> ('a, 'b, 'c, 'd, 'e, 'f) format6`
- `val unescaped : string -> string`

Key type definitions include `type ('a, 'b, 'c, 'd) scanner`; exception contracts such as `Scan_failure`; nested module or functor surfaces such as `Scanning`.

Representative type/module entries:
- `type ('a, 'b, 'c, 'd) scanner = ('a, Scanning.in_channel, 'b, 'c, 'a -> 'd, 'd) format6 -> 'c`
- `exception Scan_failure of string`
- `module Scanning :`

## Control Flow
The exported control flow is format-string driven. Callers provide a typed format description, the runtime walks that description, and user callbacks or output sinks are invoked as conversions are consumed or rendered.

## Dependencies
`Scanning`

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls. Type references show direct coupling to `Scanning`. Nested module types and functors make this interface a construction point for downstream compatibility wrappers.

## Risks
Key risks include multiple APIs signal failure by exception, so wrappers must preserve raising behavior and edge-case messages; stateful parser/formatter entry points are sensitive to malformed inputs, partial buffers, and callback side effects.

## Test/Build Signals
The path under `interfaces/4.00` is itself a build signal: this file is meant to mirror the OCaml 4.00 signature surface for `stdcompat`. Parser/formatter modules benefit from signature-level compile tests using typed format strings or lexing/parsing buffers. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
