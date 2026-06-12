# Research: sources/cmake/Source/CPack/WiX/cmWIXFeaturesSourceWriter.h

## Purpose
Declares the specialized writer for `features.wxs`.

## Important APIs/Data Structures
- Public methods cover package-registry entry emission, component-group features, component features, and generic component references.

## Control Flow
The class extends the generic XML writer with feature-specific building blocks used by the main WiX generator.

## Dependencies
Inherits from `cmWIXSourceWriter` and includes patch support and generic component metadata types.

## Integration Points
Used exclusively by `cmCPackWIXGenerator` during feature hierarchy and shortcut wiring.

## Risks
Small API changes can break coupling with generator code that assumes specific feature id conventions.

## Test/Build Signals
Compile-time signal is modest; runtime validation depends on generated feature XML and installer UI behavior.
