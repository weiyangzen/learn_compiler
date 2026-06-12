# Research: sources/coccinelle/tools/spgen/source/spgen_interactive.ml

## Purpose
Implements the interactive command-line wizard for collecting `spgen` metadata and per-rule org/report messages from a user.

## Important APIs/Data Structures
- Persistent filename ref `name`
- Input/save helpers `get_input`, `get_input_save`, `save`, `write_file`
- Prompt functions for description, confidence, limitations, keywords, options, URL, authors, comments, and per-rule messages
- `interact`

## Control Flow
`interact` prints the session banner, prompts for global metadata, iterates over patch-rule names to collect or rename rule messages, lets the user save progress to a config file, and returns the resulting `User_input.t`.

## Dependencies
Uses `User_input`, `Stdcompat.String`, `Str`, and stdlib I/O.

## Integration Points
Selected by `spgen.ml` when no config file is available or `--interactive` is requested.

## Risks
This is fully terminal-driven and stateful. It uses recursive re-prompting, magic exit text `q()`, and direct file writes, so it is unsuitable for non-interactive automation.

## Test/Build Signals
No automated tests here. Successful interactive completion and optional saved config files are the observable signals.
