# Research: sources/cmake/Source/cmMakefileUtilityTargetGenerator.h

## Purpose
Declares the concrete Unix Makefile target generator used for utility-style targets.

## Important APIs/data structures
- `cmMakefileUtilityTargetGenerator` derives from `cmMakefileTargetGenerator`.
- Public interface is intentionally small: constructor, destructor, and `WriteRuleFiles()`.
- No extra data members or helper methods are declared in this header.

## Control flow
- The thin header indicates that almost all behavior is inherited from the base class, with the implementation mainly choosing a different orchestration strategy for command-only targets.

## Dependencies
- Depends only on the base makefile target generator declaration and a forward declaration of `cmGeneratorTarget`.

## Integration points
- Used by the target-generator factory for utility-like target kinds rather than link-producing targets.
- The absence of extra protected helpers suggests the implementation is expected to compose base-class operations directly.

## Risks
- Because the class surface is minimal, behavioral differences are easy to miss during review unless the implementation is inspected.
- Any future need for utility-specific state would require widening this currently lean interface.

## Test/build signals
- Build signals are straightforward: successful construction and virtual dispatch through `WriteRuleFiles`.
- Runtime coverage should confirm that factory selection routes utility/interface targets here rather than into the library generator path.
