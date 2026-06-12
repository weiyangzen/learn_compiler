# Research: sources/coccinelle/tools/spgen/source/spgen.ml

## Purpose
Acts as the high-level driver for `spgen`, coordinating parsing, user-input acquisition, patch-rule filtering, context/script generation, and final file emission.

## Important APIs/Data Structures
- `type options`
- `make_options`
- `run`

## Control Flow
`run` validates files, resolves default config behavior, toggles parser generating mode, parses the source `.cocci`, detects whether the script is already in context mode, initializes global naming settings, acquires user input from default/config/interactive sources, generates renamed patch rules plus context and script companions, then prints the transformed original file and all generated sections.

## Dependencies
Uses `Common`, `Parse_cocci`, `Flag_parsing_cocci`, `Flag`, `Detect_patch`, `Globals`, `Spgen_config`, `Spgen_interactive`, `User_input`, `Context_rule`, `Script_rule`, and `File_transform`.

## Integration Points
This module is the central orchestrator behind the CLI in `main.ml` and the regression harness in `spgen_test.ml`.

## Risks
It relies on mutable global parser flags and mutable globals initialization order. Failures during output generation remove the partially written output file only when writing to a named output path.

## Test/Build Signals
`spgen_test.ml` is the primary verification path. Successful end-to-end generation and later `Parse_cocci.process` of the result are the key runtime signals.
