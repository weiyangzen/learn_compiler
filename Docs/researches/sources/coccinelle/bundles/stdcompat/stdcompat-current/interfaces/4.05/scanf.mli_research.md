# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/scanf.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Scanf`. Defines typed scanf-style parsers over channels, strings, and user-defined input readers. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 4 type declarations, 24 values, 0 externals, 1 exceptions, and 1 module/module-type declarations.
- Key declared types: `in_channel`, `scanbuf`, `file_name`, and `('a, 'b, 'c, 'd) scanner`.
- Key callable entry points: `stdin`, `open_in`, `open_in_bin`, `close_in`, `from_file`, `from_file_bin`, `from_string`, `from_function`, `from_channel`, and `end_of_input`.
- Exceptions surfaced directly by the interface: `Scan_failure`.
- Higher-level abstraction hooks: `Scanning`.

## Control Flow
A typed format string drives parsing: input is read from a source, conversion routines decode fields, and continuations/callbacks receive the parsed values.

## Dependencies
- signature-visible module references: `Scanning` and `Scanf`. deprecation markers present: 2. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with structured input readers, REPL tooling, and parsers that can be expressed as typed format-driven extraction.

## Risks
Typed formats do not eliminate runtime parse failure; input-consumption position, blocking behavior, and exception paths remain key hazards.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Scanf` signature for the `4.05` directory.
- Surface metrics for regression spotting: 4 type declarations, 24 values, 0 externals, 1 exceptions, and 1 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, deprecations present, and functor/module abstractions present.
