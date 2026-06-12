# Research: sources/coccinelle/tools/spgen/source/spgen.mli

## Purpose
Defines the public driver API for constructing `spgen` options and running generation.

## Important APIs/Data Structures
- Abstract `type options`
- `make_options`
- `run`

## Control Flow
The interface keeps the options record abstract so callers construct it through `make_options` rather than depending on field layout.

## Dependencies
Only string/bool/int values are exposed in signatures.

## Integration Points
Imported by `main.ml` and `spgen_test.ml`.

## Risks
Any expansion of generation configuration requires maintaining the constructor interface or widening the abstract options API.

## Test/Build Signals
Consumers compiling and generation succeeding are the practical signals.
