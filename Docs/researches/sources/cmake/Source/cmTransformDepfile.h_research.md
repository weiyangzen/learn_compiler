# Research: sources/cmake/Source/cmTransformDepfile.h

## Purpose
Declares depfile transformation support and the enum describing supported output formats.

## Important APIs/Data Structures
`cmDepfileFormat` enumerates `GccDepfile`, `MakeDepfile`, and `MSBuildAdditionalInputs`. The main API is `cmTransformDepfile(format, lg, infile, outfile)`.

## Control Flow
The header encodes a single dispatch point where callers specify the target format and local generator context.

## Dependencies
Depends on `std::string` and a forward declaration of `cmLocalGenerator`.

## Integration Points
Included by generator code that needs to rewrite dependency files after compilation.

## Risks
Adding a new enum value requires synchronized implementation updates; otherwise callers may compile but fall through at runtime.

## Test/Build Signals
Compile-time consistency between this enum and the `.cxx` switch statement is the local build signal.
