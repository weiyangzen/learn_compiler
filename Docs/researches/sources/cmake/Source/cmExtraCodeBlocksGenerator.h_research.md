# Research: sources/cmake/Source/cmExtraCodeBlocksGenerator.h

## Purpose
Declares the deprecated CodeBlocks extra generator responsible for translating CMake project structure into CodeBlocks project files.

## Important APIs/Data Structures
- Inherits from `cmExternalMakefileProjectGenerator`.
- Public surface consists of constructor, `GetFactory`, and `Generate`.
- `CbpUnit` stores the set of targets associated with one file unit.
- Private helpers cover project-file creation, dummy object-library files, compiler/target-type mapping, make-command construction, and XML target emission.

## Control Flow
The header defines a single-entry generation path: `Generate` dispatches to project-file creation, which in turn uses the helper methods to construct XML sections and target metadata.

## Dependencies
- Shared extra-generator base class.
- Forward declarations for `cmGeneratorTarget`, `cmLocalGenerator`, `cmMakefile`, and `cmXMLWriter`.

## Integration Points
This class integrates with CMake’s project map and target graph through the extra-generator framework. The dummy-target helper also bridges an impedance mismatch between CodeBlocks expectations and CMake object-library outputs.

## Risks
- Most logic is private and format-specific, so any CodeBlocks schema changes require touching internal helpers rather than higher-level generic code.
- The header exposes raw pointers across helpers, reflecting reliance on the existing generation graph lifetime.

## Test/Build Signals
Header-level signals are straightforward inheritance and forward-declaration correctness. Runtime tests should exercise target-type mapping, dummy object-library handling, and project-file generation across supported primary generators.
