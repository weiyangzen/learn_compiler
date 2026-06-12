# Research: sources/cmake/Source/cmLinkLineDeviceComputer.h

## Purpose
Declares the CUDA device-link specialization of `cmLinkLineComputer` plus the free predicate used to decide whether a target needs device linking.

## Important APIs/Data Structures
- Inherits from `cmLinkLineComputer`.
- Adds `ComputeRequiresDeviceLinking(...)` and `ComputeRequiresDeviceLinkingIPOFlag(...)`.
- Overrides `ComputeLinkLibraries(...)` and `GetLinkerLanguage(...)`.
- Declares `requireDeviceLinking(cmGeneratorTarget&, cmLocalGenerator&, std::string const&)`.

## Control Flow
The class is selected when device linking is in play; callers use either the free predicate or the subclass methods to branch into CUDA-specific behavior.

## Dependencies
Depends on `cmLinkLineComputer.h` and forward-declares link/generator helper types.

## Integration Points
It ties the generic link-line computer to CUDA-specific target-property analysis and command emission.

## Risks
The split between class override and free helper means callers must know which API answers selection vs. emission.

## Test/Build Signals
Tests should verify `"CUDA"` linker-language reporting and correct selection of this specialization.
