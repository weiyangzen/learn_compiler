# Research: sources/cmake/Source/cmWhileCommand.cxx

## Purpose
Implements the CMake-language `while()` command using a function blocker that captures the loop body and replays it until the condition becomes false or control flow exits.

## Important APIs/Data Structures
- `cmWhileCommand` validates arguments and registers a `cmWhileFunctionBlocker` with the current `cmMakefile`.
- `cmWhileFunctionBlocker` derives from `cmFunctionBlocker` and defines `StartCommandName`, `EndCommandName`, `ArgumentsMatch`, and `Replay`.
- `Replay` uses `cmConditionEvaluator`, `cmExecutionStatus`, and expanded arguments to execute the loop body.

## Control Flow
When `while()` is first encountered, `cmWhileCommand` does not execute the body immediately. Instead, it installs a blocker and returns. Later, the blocker receives the captured functions between `while` and `endwhile`; `Replay` repeatedly evaluates the condition and runs the stored commands until the condition fails.

Within each iteration, the implementation creates a fresh `cmExecutionStatus` for each nested command and propagates `return()`, `break()`, `continue()`, exit codes, and fatal errors in the expected CMake-language way. Condition-evaluation diagnostics are deferred or enforced depending on policy `CMP0130`.

## Dependencies
- `cmConditionEvaluator` for condition parsing and truth evaluation.
- `cmFunctionBlocker`, `cmListFileCache`, and `cmMakefile` for block capture and replay.
- `cmPolicies`, `cmMessageType`, `cmOutputConverter`, and `cmSystemTools` for policy-sensitive diagnostics and fatal-error state.

## Integration Points
This file sits directly in the CMake interpreter path. It depends on the makefile’s loop-block stack, command execution engine, argument expansion, and policy system, so behavior is tightly integrated with the rest of the scripting runtime.

## Risks
The policy-based tolerance for condition errors can mask mistakes in legacy projects until `CMP0130` is set to `NEW`. Control-flow propagation is subtle: missing one status path would alter loop semantics. The blocker compares `endwhile()` arguments structurally, so mismatched terminators are caught through the blocker mechanism rather than ad hoc parsing.

## Test/Build Signals
Relevant tests should cover normal iteration, `break`, `continue`, `return`, `cmake_language(EXIT ...)`, nested loops, mismatched `endwhile()` arguments, and `CMP0130` in `OLD`, `WARN`, and `NEW` modes.
