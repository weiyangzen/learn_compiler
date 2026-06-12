# Research: sources/coccinelle/popl/pretty_print_popl.mli

## Purpose
Declares the debugging printers for the POPL intermediate AST.

## Important APIs/Data Structures
Exports `val pretty_print : Ast_popl.sequence -> unit` and `val pretty_print_e : Ast_popl.element -> unit`.

## Control Flow
The interface contains no logic and simply defines the supported print entry points.

## Dependencies
Depends on `Ast_popl`.

## Integration Points
Used by developers or debugging code that needs to inspect POPL sequences and elements.

## Risks
The interface does not distinguish diagnostic output from stable serialization, so consumers should not treat it as a durable format.

## Test/Build Signals
Compilation is the direct signal; manual output inspection is the practical behavioral check.
