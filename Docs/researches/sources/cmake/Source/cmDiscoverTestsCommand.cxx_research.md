# Research: sources/cmake/Source/cmDiscoverTestsCommand.cxx

## Purpose
Implements the `discover_tests()` command that registers a generated test-discovery script rather than discovering tests immediately during configure time.

## Important APIs/Data Structures
- Entry point `cmDiscoverTestsCommand(...)`.
- Local `Arguments` struct extends `cmTestDiscoveryArgs` with `CommandExpandLists` and `Configurations`.
- `DiscoveryGenerator` derives from `cmTestGenerator` and overrides `GenerateScriptForConfig`.
- Uses `cmArgumentParser`, `cmGeneratorExpression`, and `cmTestGenerator` helpers.

## Control Flow
The command parses arguments with a prebuilt parser, reports makefile-level argument errors, rejects unknown tokens, and then installs a `DiscoveryGenerator` into the makefile. Later, `GenerateScriptForConfig` emits a `discover_tests(...)` script block per configuration, evaluating generator expressions in properties and command fragments against the local generator context.

## Dependencies
Depends on command parser helpers, `cmExecutionStatus`, generator-expression machinery, listfile backtraces, `cmTestDiscovery`, and `cmTestGenerator`.

## Integration Points
This command connects configure-time command parsing to generate-time test discovery scripts. It relies on `cmMakefile::AddTestGenerator` and the broader CTest integration model.

## Risks
The command defers real discovery, so correctness depends on the generated script matching the intended configure-time semantics. Property vectors are consumed as name/value pairs, so malformed upstream data would break script output structure.

## Test/Build Signals
Strong signals include parser acceptance/rejection, generator-expression evaluation in emitted scripts, configuration filtering, and preserved backtraces in generated code.
