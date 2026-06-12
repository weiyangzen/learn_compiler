# Research: sources/coccinelle/read_options.mli

## Purpose
Declares the configuration-reader entry point that merges `.cocciconfig` options with an existing argument list.

## Important APIs/Data Structures
Exports `val read_options : string list -> string list -> string list`, with comments indicating the first list is options that take arguments and the second is the original argument list.

## Control Flow
No implementation logic appears in the interface.

## Dependencies
No external type dependencies beyond standard lists.

## Integration Points
Called by startup or argument-processing code that wants config-file driven augmentation of CLI options.

## Risks
The signature does not describe precedence or file search order; callers must rely on implementation details or external documentation.

## Test/Build Signals
Compilation and CLI integration tests are the relevant signals.
