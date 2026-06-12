# Research: sources/cmake/Source/cmMacroCommand.h

## Purpose
`cmMacroCommand.h` is the public declaration point for the built-in CMake `macro()` command implementation. It exposes the single command entry used by the interpreter to begin capturing a `macro() ... endmacro()` block.

## Important APIs/Data Structures
- `bool cmMacroCommand(std::vector<std::string> const& args, cmExecutionStatus& status);`
  - `args`: already expanded/simple argument vector for the initial `macro(...)` line.
  - `status`: command execution state used for reporting failures.
- Forward declaration of `cmExecutionStatus` keeps the interface light.

## Control Flow
The header itself contains no runtime logic. Its declared function is the handoff from the command dispatcher into the macro-definition implementation in `cmMacroCommand.cxx`. That implementation installs a blocker so later listfile parsing can capture the macro body until `endmacro`.

## Dependencies
- `cmConfigure.h` for build configuration.
- Standard library containers `std::vector` and `std::string`.
- `cmExecutionStatus` forward declaration for interpreter status plumbing.

## Integration Points
This declaration is part of the command-registration surface used by the CMake interpreter. Other compilation units can reference `cmMacroCommand` without pulling in the heavier implementation details from `cmMacroCommand.cxx`.

## Risks
- The header is intentionally thin, so almost all behavioral understanding lives in the `.cxx`; readers who stop here will miss textual substitution semantics and scope behavior.
- Because the function accepts plain strings, argument validation and richer structure are deferred to implementation-time logic.

## Test/Build Signals
- Build signal is minimal: this is a stable command declaration with no conditional compilation.
- Tests belong to the implementation behavior, but build failures here would most likely be signature drift between command registration sites and the implementation file.
