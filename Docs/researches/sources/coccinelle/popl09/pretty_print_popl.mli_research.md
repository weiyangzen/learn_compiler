# Research: sources/coccinelle/popl09/pretty_print_popl.mli

## Purpose
Declares the POPL09 debugging printers.

## Important APIs/Data Structures
Exports `val pretty_print : Ast_popl.sequence -> unit` and `val pretty_print_e : Ast_popl.element -> unit`.

## Control Flow
The interface contains no execution logic.

## Dependencies
Depends on `Ast_popl`.

## Integration Points
Available to debugging and diagnostic code across the POPL09 pipeline.

## Risks
As with the older printer interface, consumers should treat the output as diagnostic rather than stable serialization.

## Test/Build Signals
Compilation and visual inspection of emitted forms are the main signals.
