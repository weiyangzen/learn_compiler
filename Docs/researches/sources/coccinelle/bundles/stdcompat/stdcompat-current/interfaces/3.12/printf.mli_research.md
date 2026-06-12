# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.12/printf.mli

## Purpose
This file captures the OCaml 3.12 public interface for `printf` inside `stdcompat`. Its role is to pin formatted I/O and typed format-string compatibility so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `fprintf`, `printf`, `eprintf`, `ifprintf`, `sprintf`, `bprintf`, `kfprintf`, `ksprintf`, `kbprintf`, `kprintf`. The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val fprintf : out_channel -> ('a, out_channel, unit) format -> 'a`
- `val printf : ('a, out_channel, unit) format -> 'a`
- `val eprintf : ('a, out_channel, unit) format -> 'a`
- `val ifprintf : 'a -> ('b, 'a, unit) format -> 'b`
- `val sprintf : ('a, unit, string) format -> 'a`
- `val bprintf : Buffer.t -> ('a, Buffer.t, unit) format -> 'a`
- `val kfprintf : (out_channel -> 'a) -> out_channel -> ('b, out_channel, unit, 'a) format4 -> 'b`
- `val ksprintf : (string -> 'a) -> ('b, unit, string, 'a) format4 -> 'b`
- `val kbprintf : (Buffer.t -> 'a) -> Buffer.t -> ('b, Buffer.t, unit, 'a) format4 -> 'b`
- `val kprintf : (string -> 'a) -> ('b, unit, string, 'a) format4 -> 'b`

nested module or functor surfaces such as `CamlinternalPr`.

Representative type/module entries:
- `module CamlinternalPr :`

## Control Flow
The exported control flow is format-string driven. Callers provide a typed format description, the runtime walks that description, and user callbacks or output sinks are invoked as conversions are consumed or rendered.

## Dependencies
`Buffer`, `Obj`, `Sformat`

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls. Type references show direct coupling to `Buffer`, `Obj`, `Sformat`. Nested module types and functors make this interface a construction point for downstream compatibility wrappers.

## Risks
Key risks include the surface depends on runtime primitives, so behavior can differ across compiler versions or runtime configurations; stateful parser/formatter entry points are sensitive to malformed inputs, partial buffers, and callback side effects.

## Test/Build Signals
The path under `interfaces/3.12` is itself a build signal: this file is meant to mirror the OCaml 3.12 signature surface for `stdcompat`. Successful builds require the expected runtime primitive names and calling conventions to remain available. Parser/formatter modules benefit from signature-level compile tests using typed format strings or lexing/parsing buffers. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
