# Research: sources/cmake/Source/cmOptionCommand.h

## Purpose

`cmOptionCommand.h` declares the implementation entry point for the CMake-language `option()` command. It is a small command-registration header whose role is to expose one callable function to the parser/execution layer.

## Important APIs and Data Structures

The only API is:

`bool cmOptionCommand(std::vector<std::string> const& args, cmExecutionStatus& status);`

That signature reveals the command model used by CMake's scripting engine:

- raw command arguments arrive as a vector of strings
- command-side effects and error reporting flow through `cmExecutionStatus`
- a boolean return value communicates success vs fatal command failure

The brief comment block identifies the semantic contract: provide an option to the user.

## Control Flow

The header itself has no logic, but the function signature implies a standard command lifecycle:

1. parse arguments from the listfile layer
2. inspect and mutate execution state through `cmExecutionStatus`
3. return success/failure to the caller

That matches the rest of CMake's command implementation pattern.

## Dependencies

The header depends only on `std::string`, `std::vector`, and a forward declaration of `cmExecutionStatus`. It keeps command registration lightweight and avoids including makefile/state internals here.

## Integration Points

This declaration is consumed by the code that registers and dispatches built-in CMake commands. It is the public hook connecting the parser/executor to the concrete implementation in `cmOptionCommand.cxx`.

## Risks

There is little algorithmic risk in the header itself. The main contract risk is that any future change to the standard command signature would require coordinated updates across the command-registration infrastructure. The sparse comment also means most behavioral nuance lives out-of-line in the implementation and policy documentation.

## Test/Build Signals

Build signals are mainly compile/link correctness of the command-registration path. Functional tests should exercise the implementation rather than the header, but the stable signature declared here is what enables those tests to reach the command through the normal CMake execution stack.
