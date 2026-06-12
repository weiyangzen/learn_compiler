# Research: sources/cmake/Source/cmFindProgramCommand.h

## Purpose
Declares the `cmFindProgramCommand` specialization of `cmFindBase` for locating executable programs.

## Important APIs/Data Structures
- Public surface is the constructor and `InitialPass`.
- Private helpers partition the search into normal path search, per-directory versus per-name strategies, app bundle search, and bundle executable extraction.
- The wrapper `bool cmFindProgram(...)` exposes the command in procedural form.

## Control Flow
- The class contract is straightforward: initialize command defaults, parse standard `find_*` arguments, then delegate to either normal executable search or macOS app-bundle logic.
- Separate helpers imply that executable naming, path ordering, and bundle support are all implementation-controlled rather than left to `cmFindBase`.

## Dependencies
- Inherits from `cmFindBase`.
- Depends only on standard strings/vectors and `cmExecutionStatus` at the declaration layer.

## Integration Points
- Sits beside other `find_*` command classes and relies on the common base for user-facing argument semantics.
- Private helper split mirrors platform-specific behavior implemented in the `.cxx`.

## Risks
- Most behavior is hidden in the implementation, so header drift is low-risk, but any signature change must stay aligned with command registration code.
- The app-bundle helper indicates a platform-specific branch that needs continued support if search modes evolve.

## Test/Build Signals
- Build verification is mainly that the wrapper and class remain declared consistently.
- Behavioral tests target the implementation path, especially search ordering and bundle support.
