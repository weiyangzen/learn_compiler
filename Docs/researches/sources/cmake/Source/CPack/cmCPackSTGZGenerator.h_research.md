# Research: sources/cmake/Source/CPack/cmCPackSTGZGenerator.h

## Purpose
Declares the self-extracting TGZ generator specialization that adds header generation on top of the archive generator.

## Important APIs/Data Structures
- Inherits from `cmCPackArchiveGenerator`.
- Overrides `PackageFiles()`, `InitializeInternal()`, and `GenerateHeader(std::ostream*)`.
- Constructor/destructor establish the specialized archive mode in the implementation file.

## Control Flow
The header indicates a narrow extension model: initialize template-related defaults, generate the package through the archive base, and override header generation to prepend shell bootstrap content.

## Dependencies
- `cmCPackArchiveGenerator` and, transitively, `cmCPackGenerator`.
- Forward declaration needs only an output stream interface.

## Integration Points
- Registered as a CPack generator with archive-based behavior but a distinct `.sh` output identity.
- Relies on the base archive pipeline for payload creation while owning the shell-header customization points.

## Risks
- The small API surface hides behavior that is sensitive to shell-template correctness and permission handling.
- Any change in archive superclass header expectations could break this generator's override contract.

## Test/Build Signals
Compilation verifies archive-generator compatibility. Runtime validation should cover header generation, executable output, and correct packaging of one or multiple generated archives.
