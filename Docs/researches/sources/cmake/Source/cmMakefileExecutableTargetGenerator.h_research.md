# Research: sources/cmake/Source/cmMakefileExecutableTargetGenerator.h

## Purpose
`cmMakefileExecutableTargetGenerator.h` declares the Unix Makefiles generator specialization responsible for executable targets.

## Important APIs/Data Structures
- `class cmMakefileExecutableTargetGenerator : public cmMakefileTargetGenerator`
- Constructor: `cmMakefileExecutableTargetGenerator(cmGeneratorTarget* target)`
- `WriteRuleFiles() override`: main entry point for writing executable-specific rule files.
- Protected helpers:
  - `WriteExecutableRule(bool relink)`
  - `WriteDeviceExecutableRule(bool relink)`
  - `WriteNvidiaDeviceExecutableRule(bool relink, std::vector<std::string>& commands, std::string const& targetOutput)`
- Private state:
  - `std::string DeviceLinkObject`

## Control Flow
The class declaration exposes a two-stage executable generation model:
1. `WriteRuleFiles()` orchestrates full file emission.
2. Specialized helper methods write the final executable rule and any CUDA device-link rule variants.

The presence of the `relink` parameter on multiple methods makes relink-before-install behavior part of the class contract, not an incidental implementation detail.

## Dependencies
- `cmMakefileTargetGenerator` base class for shared Unix Makefiles target-generation behavior.
- Forward-declared `cmGeneratorTarget`.
- Standard library `std::string` and `std::vector`.

## Integration Points
This type is one leaf in the target-generator hierarchy. It is selected for executable targets and extends the shared makefile target generation base with executable-specific linking behavior, including device-link support.

## Risks
- The header reveals CUDA/device-link functionality but not the conditions under which it applies; readers need the implementation to understand when `DeviceLinkObject` participates.
- Virtual protected helpers mean subclass behavior could drift if the hierarchy changes, though no subclassing intent is shown here.

## Test/Build Signals
- The override on `WriteRuleFiles()` is the primary API contract and likely the main integration seam for generator tests.
- Presence of dedicated device-link helpers signals that CUDA-enabled executable generation deserves separate test coverage from ordinary link rule emission.
