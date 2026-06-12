# Research: sources/coccinelle/parsing_cocci/cocci_args.mli

## Purpose
`cocci_args.mli` exposes the API for reading extra command-line arguments embedded in semantic patch files. It defines a small preprocessing hook for CLI setup.

## Important APIs/Data Structures
The interface exports `read_args : string list -> string list`. The doc comment clarifies the intended semantics: extract arguments from referenced `.cocci` files and return them in a form that can be inserted after the binary name in the effective command line.

## Control Flow
The single signature implies a pure transformation from the original argv-style list to a derived list of extra arguments. It does not claim to return the full merged argv, only the discovered arguments themselves.

## Dependencies
The interface is self-contained and does not depend on AST types. Its consumer only needs ordinary `string list` command-line data.

## Integration Points
This API is suited for command-line bootstrap code that wants to augment process arguments before deeper parsing. It complements `command_line.command_line`, which handles inline `-sp` patch text rather than file-embedded directives.

## Risks
Because the interface does not encode error behavior, callers need to know from implementation behavior whether malformed embedded arguments raise exceptions or merely produce warnings. That ambiguity is an integration risk if upstream code expects robust best-effort parsing.

## Test/Build Signals
The interface comment is the main behavioral signal. Tests should verify placement semantics and confirm that embedded arguments are collected from all referenced semantic patch files.
