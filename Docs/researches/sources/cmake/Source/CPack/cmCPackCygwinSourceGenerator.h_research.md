# Research: sources/cmake/Source/CPack/cmCPackCygwinSourceGenerator.h

## Purpose
Declares the Cygwin source-package generator specialization.

## Important APIs/Data Structures
- Overrides packaging install prefix, initialization, packaging, and output extension logic.
- Stores mutable `InstallPrefix` and `OutputExtension` strings derived from package naming.

## Control Flow
The header indicates a subclass with custom naming/state rewrites layered on top of generic archive generation.

## Dependencies
Inherits from `cmCPackArchiveGenerator`.

## Integration Points
Used for Cygwin source-release packaging, where the outer archive structure differs from a normal one-pass archive generator.

## Risks
The custom prefix and extension behavior are tightly coupled to the implementation’s two-stage packaging process.

## Test/Build Signals
Compile-time signal is low; runtime packaging tests are the real validation.
