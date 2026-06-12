# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.01/format.mli

## Purpose
This file captures the OCaml 4.01 public interface for `format` inside `stdcompat`. Its role is to pin formatted I/O and typed format-string compatibility so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `open_box`, `close_box`, `print_string`, `print_as`, `print_int`, `print_float`, `print_char`, `print_bool`, `print_space`, `print_cut`, .... The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val open_box : int -> unit`
- `val close_box : unit -> unit`
- `val print_string : string -> unit`
- `val print_as : int -> string -> unit`
- `val print_int : int -> unit`
- `val print_float : float -> unit`
- `val print_char : char -> unit`
- `val print_bool : bool -> unit`
- `val print_space : unit -> unit`
- `val print_cut : unit -> unit`
- `val print_break : int -> int -> unit`
- `val print_flush : unit -> unit`
- `val print_newline : unit -> unit`
- `val force_newline : unit -> unit`
- `val print_if_newline : unit -> unit`
- `val set_margin : int -> unit`
- `val get_margin : unit -> int`
- `val set_max_indent : int -> unit`
- `val get_max_indent : unit -> int`
- `val set_max_boxes : int -> unit`
- `...`

Key type definitions include `type tag`, `type formatter_out_functions`, `type formatter_tag_functions`, `type formatter`.

Representative type/module entries:
- `type tag = string`
- `type formatter_out_functions = { out_string: string -> int -> int -> unit ; out_flush: unit -> unit ; out_newline: unit -> unit ; out_spaces: int -> unit }`
- `type formatter_tag_functions = { mark_open_tag: tag -> string ; mark_close_tag: tag -> string ; print_open_tag: tag -> unit ; print_close_tag: tag -> unit }`
- `type formatter`

## Control Flow
The exported control flow is format-string driven. Callers provide a typed format description, the runtime walks that description, and user callbacks or output sinks are invoked as conversions are consumed or rendered.

## Dependencies
`Buffer`

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls. Type references show direct coupling to `Buffer`.

## Risks
Key risks include stateful parser/formatter entry points are sensitive to malformed inputs, partial buffers, and callback side effects.

## Test/Build Signals
The path under `interfaces/4.01` is itself a build signal: this file is meant to mirror the OCaml 4.01 signature surface for `stdcompat`. Parser/formatter modules benefit from signature-level compile tests using typed format strings or lexing/parsing buffers. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
