# Research: sources/cmake/Source/CTest/cmCTestCommand.cxx

## Purpose
Implements the common command-call operator for CTest script commands. It expands list-file arguments using the active `cmMakefile` and then dispatches to the command's `InitialPass()` implementation.

## Important APIs/Data Structures
- `cmCTestCommand::operator()(std::vector<cmListFileArgument> const&, cmExecutionStatus&) const`.
- Uses `cmExecutionStatus::GetMakefile()` and `cmMakefile::ExpandArguments(...)`.

## Control Flow
When a CTest script command is invoked, this operator retrieves the current makefile, expands variables and argument lists into `std::vector<std::string>`, and short-circuits with success if expansion itself already reported an error. Otherwise it delegates to the derived command's `InitialPass()`.

## Dependencies
- `cmExecutionStatus`.
- `cmMakefile` argument expansion behavior.
- Derived classes implementing `InitialPass()`.

## Integration Points
- This is the shared entry point used by all subclasses of `cmCTestCommand`, including handler commands like build, configure, and coverage.
- It preserves CMake script semantics by letting the makefile perform argument expansion before command-specific parsing.

## Risks
- Silent `true` return on expansion failure is intentional but subtle: the actual error is expected to have been reported elsewhere, so callers must understand that "command returned true" can still mean "skip due to prior expansion failure."
- Any change in `ExpandArguments()` semantics affects every CTest script command.

## Test/Build Signals
This file is small, so unit or integration tests should focus on argument expansion edge cases and confirmation that derived `InitialPass()` methods receive already-expanded strings.
