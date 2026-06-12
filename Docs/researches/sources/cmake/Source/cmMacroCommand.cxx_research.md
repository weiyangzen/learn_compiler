# Research: sources/cmake/Source/cmMacroCommand.cxx

## Purpose
`cmMacroCommand.cxx` implements the CMake-language `macro()` command. It captures `macro(...) ... endmacro()` bodies, registers them as scripted commands, and expands macro arguments textually when the macro is invoked later.

## Important APIs/Data Structures
- `cmMacroCommand(...)`: entry point for the `macro` command; installs a function blocker.
- `cmMacroFunctionBlocker`: captures the macro definition block until `endmacro`.
- `cmMacroHelperCommand`: callable object registered as the executable implementation of the new macro.
- Stored definition state in `cmMacroHelperCommand`:
  - `Args`: macro signature, with the macro name at index 0.
  - `Functions`: captured `cmListFileFunction` body.
  - `Policies` / `Diagnostics`: snapshots of policy and diagnostic state at definition time.
  - `FilePath`: definition-site file path for scope creation.
- `cmMakefile::MacroPushPop`: establishes macro execution scope without function variable scope semantics.
- `cmExecutionStatus`: carries errors, nested errors, `return`, `break`, `continue`, and script exit propagation.

## Control Flow
`cmMacroCommand` validates that a macro name exists, then pushes a `cmMacroFunctionBlocker` onto the makefile. The blocker claims commands until `endmacro`, checks that `endmacro` optionally names the same macro, and on replay creates a `cmMacroHelperCommand` populated with the captured body plus recorded policies/diagnostics. It then registers that helper through `cmState::AddScriptedCommand`.

When the defined macro is later invoked, `cmMacroHelperCommand::operator()`:
1. Expands invocation arguments with `cmMakefile::ExpandArguments`.
2. Verifies enough actual arguments were provided for the formal parameters.
3. Enters a macro scope via `cmMakefile::MacroPushPop`.
4. Computes textual replacements for `${formal}`, `${ARGC}`, `${ARGN}`, `${ARGV}`, and `${ARGVn}`.
5. Iterates each captured `cmListFileFunction`, rewriting non-bracket arguments by string replacement.
6. Re-executes each rewritten command through `cmMakefile::ExecuteCommand`.
7. Propagates nested errors and control-flow signals (`return`, `break`, `continue`, exit code) back to the caller.

The implementation is deliberately macro-like: it performs textual substitution instead of function-style local binding.

## Dependencies
- `cmFunctionBlocker`, `cmListFileFunction`, and `cmListFileArgument` for block capture and replay.
- `cmMakefile` for argument expansion, command execution, policy/diagnostic recording, and macro scope management.
- `cmState` / `cmStateEnums` for scripted command registration.
- `cmSystemTools::ReplaceString` for textual placeholder replacement.
- `cmList`, `cmRange`, and string helpers for list flattening and message construction.
- `cmPolicies` and `cmDiagnostics` for preserving definition-time behavior.

## Integration Points
- Adds scripted macro commands into the central command registry via `cmState`.
- Depends on makefile execution plumbing to run captured bodies as normal CMake commands.
- Participates in policy evolution through `CMP0217`, which controls whether the `MACROS` directory property is appended.
- Integrates with generic control-flow handling by forwarding `return`, `break`, `continue`, and exit code signals.

## Risks
- Substitution is textual, not lexical; replacing `${formal}` inside command arguments can produce surprising results compared with function scoping.
- Only non-bracket arguments are rewritten, so mixed delimiter behavior matters.
- Incorrect argument counts fail only on too-few arguments; extra arguments are routed through `${ARGN}` / `${ARGV}` semantics.
- Nested command failure relies on `ExecuteCommand` having already emitted a detailed error, so debugging assumes call-stack reporting remains intact.

## Test/Build Signals
- Good behavioral test targets are argument substitution paths for `${ARGC}`, `${ARGN}`, `${ARGV}`, and indexed `${ARGVn}`.
- Control-flow propagation is critical: tests should cover `return()`, loop `break()/continue()`, and `cmake_language(EXIT)` inside macros.
- Policy/diagnostic snapshotting is part of the contract, especially around `CMP0217`.
- No platform guards exist here; this is core interpreter behavior and should be exercised by CMake-language tests rather than platform-specific build tests.
