# Research: sources/coccinelle/bundles/pyml/pyml-current/pytop.ml

## Purpose
`pytop.ml` configures an OCaml toplevel session for PyML usage. It ensures the PyML library directory is added to the toplevel search path and installs `Py.Object.format_repr` as a printer.

## Important APIs/Data Structures
- `eval_exn str`: helper that lexes and parses a toplevel phrase from a string and executes it through `Toploop.execute_phrase`.
- Toploop integrations:
  `Lexing.from_string`,
  `Toploop.parse_toplevel_phrase`,
  `Toploop.execute_phrase`.
- `Pymltop_libdir.libdir`: external build-generated location used to point the toplevel at the library directory.

## Control Flow
- `eval_exn` converts a string into a toplevel phrase and executes it, returning the boolean result from `Toploop.execute_phrase`.
- The module’s top-level side effects perform two assertions:
  one for `#directory "<libdir>";;`
  and one for `#install_printer Py.Object.format_repr;;`.
- If either directive fails, module initialization aborts via `assert`.

## Dependencies
- `Lexing`, `Toploop`, `Format`, `Printf`.
- Build-generated `Pymltop_libdir`.
- The `Py` library for the installed printer function.

## Integration Points
- Intended for custom OCaml toplevel startup, likely paired with a `pytop` executable or `ocamlmktop` workflow.
- Shares purpose with `pyutop.ml`, but targets the standard OCaml toplevel rather than UTop.

## Risks
- The file assumes `Toploop` is available and the linked binary is a toplevel-capable executable.
- Startup failures are hard assertions, not recoverable diagnostics.
- The library directory path is injected externally, so packaging mistakes will show up immediately here.

## Test/Build Signals
- There are no dedicated tests in this file, but successful startup is indirectly validated when interactive workflows load PyML and printers behave correctly.
