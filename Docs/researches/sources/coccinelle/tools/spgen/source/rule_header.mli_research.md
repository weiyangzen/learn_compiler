# Research: sources/coccinelle/tools/spgen/source/rule_header.mli

## Purpose
Defines the external interface for assembling and printing SmPL rule headers.

## Important APIs/Data Structures
- Abstract `type t`
- `generate`
- `print`
- `print_declaration`

## Control Flow
The signature exposes construction and two printing levels: full header or just the declaration line.

## Dependencies
Refers to `Ast_cocci.dependency`, `Ast_cocci.exists`, and `Meta_variable.t`.

## Integration Points
Imported anywhere `spgen` needs to emit or rewrite rule headers.

## Risks
Any future extension of header semantics must pass through this interface, or downstream modules cannot access it.

## Test/Build Signals
Compilation of generators and successful parsing of produced rule headers are the key signals.
