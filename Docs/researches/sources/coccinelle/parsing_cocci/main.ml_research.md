# Research: sources/coccinelle/parsing_cocci/main.ml

## Purpose
This file is the command-line entrypoint for the parsing_cocci executable. It gathers CLI arguments and delegates real work to `Parse_cocci.process`.

## Important APIs/data structures
- Mutable refs `file`, `isofile`, and `verbose` hold parsed command-line state.
- `anonymous`: first anonymous argument becomes the input filename; second becomes an optional iso file.
- `speclist`: currently exposes only `-v` to control printing of parse results.
- `usage`: generated usage banner.
- `main`: parses arguments, validates input presence, and invokes `Parse_cocci.process`.

## Control flow
1. `main` calls `Arg.parse speclist anonymous usage`.
2. Anonymous arguments are assigned in order: semantic-patch file first, optional iso file second.
3. If no input file was provided, it raises `failwith "filename required"`.
4. Otherwise it calls `Parse_cocci.process !file !isofile !verbose`.
5. `let _ = main ()` makes this run at program startup.

## Dependencies
- `Arg`, `Filename`, `Sys`, and `Printf` provide CLI plumbing.
- `Parse_cocci.process` is the real parser/driver entrypoint used by this wrapper.

## Integration points
- This module is the binary-facing shell around the rest of `parsing_cocci`.
- The optional `isofile` argument shows command-line support for additional isomorphism input.
- `verbose` is passed straight through, so parse-result printing policy is delegated downstream.

## Risks
- Argument handling is minimal: extra anonymous arguments beyond the first two silently overwrite only `isofile` semantics by repeated assignment logic.
- Errors are plain `failwith`, which is adequate for a developer tool but not structured UX.
- Because the module immediately executes `main`, it is suited for a standalone executable rather than library reuse.

## Test/build signals
- The file itself is tiny; the main build signal is successful linkage against `Parse_cocci`.
- CLI behavior can be validated with smoke tests around missing filenames, `-v`, and optional iso-file forwarding.
- The commented-out `Parse_cocci.parse_and_merge` line shows the entrypoint has been intentionally narrowed to `process`.
