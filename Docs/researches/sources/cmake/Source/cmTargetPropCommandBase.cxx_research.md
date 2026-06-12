# Research: sources/cmake/Source/cmTargetPropCommandBase.cxx

## Purpose
Implements the shared parser/executor for target property commands like include directories, compile options, sources, and precompile headers. It centralizes target lookup, scope parsing, target-type validation, and property fan-out.

## Important APIs/Data Structures
Core methods are `HandleArguments`, `ProcessContentArgs`, `PopulateTargetProperties`, and `HandleInterfaceContent`. The implementation stores the active `cmMakefile`, `cmExecutionStatus`, current `cmTarget*`, and the logical property name being handled.

## Control Flow
`HandleArguments` validates arity, rejects alias/symbolic targets, resolves the target, enforces target-type constraints, parses optional modifiers like `SYSTEM`, `BEFORE`, `AFTER`, and `REUSE_FROM`, then iterates over repeated `PUBLIC`/`PRIVATE`/`INTERFACE` groups. `ProcessContentArgs` extracts one scope block and enforces interface-only restrictions for imported/interface targets and private-only restrictions for utility targets. `PopulateTargetProperties` routes `PRIVATE`/`PUBLIC` data to direct handlers and `INTERFACE`/`PUBLIC` data to interface-property handling. The default interface implementation prepends by rewriting `INTERFACE_<prop>` or appends through `AppendProperty`.

## Dependencies
Depends on `cmExecutionStatus`, `cmMakefile`, `cmGlobalGenerator`, `cmTarget`, `cmStateTypes`, and `cmValue`.

## Integration Points
Most `cmTarget*Command.cxx` files in this subset subclass this base and override only missing-target diagnostics, direct content storage, and sometimes interface behavior or special property parsing.

## Risks
Because many commands inherit this path, a bug here affects multiple user-facing commands at once. The parser assumes scope keywords delimit content blocks cleanly, so malformed generator-expression or keyword-like content must be handled by higher-level quoting rules.

## Test/Build Signals
The file embeds many direct error paths, making command-level negative tests especially important. Successful builds also show the derived command classes still match the protected virtual interface expected here.
