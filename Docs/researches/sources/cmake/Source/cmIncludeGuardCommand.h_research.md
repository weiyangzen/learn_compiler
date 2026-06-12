# Research: sources/cmake/Source/cmIncludeGuardCommand.h

## Purpose
Declares the `include_guard()` command and documents its three scope modes.

## Important APIs/Data Structures
- `bool cmIncludeGuardCommand(std::vector<std::string> const& args, cmExecutionStatus& status);`
- Header comment records the supported scope model: unnamed variable scope, `DIRECTORY`, and `GLOBAL`.

## Control Flow
The header presents a single command handler. The implementation decides whether to set or consult variables, directory properties, or global properties and whether to short-circuit execution.

## Dependencies
Only standard string/vector types and `cmExecutionStatus` are required at interface level.

## Integration Points
Included by the command table for the `include_guard` language feature.

## Risks
The comment is part of the contract and must stay aligned with actual scope behavior. Mismatch between documented and implemented semantics would be user-visible quickly.

## Test/Build Signals
The declaration itself has minimal build risk. Runtime validation belongs in include-guard behavior tests.
