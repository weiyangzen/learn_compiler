# Research: sources/cmake/Source/CTest/cmCTestDiscoverTests.cxx

## Purpose
Implements CTest’s dynamic test discovery helper: run a command, parse its stdout with a regex, and register discovered tests and properties on a `cmCTestTestHandler`.

## Important APIs/Data Structures
The exported function is `cmCTestDiscoverTests(...)`. Internally, `DiscoveryProperties` interprets discovery property key/value pairs for environment, environment modification, timeout, and working directory. `RegexReplacer` rewrites template strings using regex capture groups from each discovered output line.

## Control Flow
The function compiles `args.DiscoveryMatch` into an anchored regex, builds an execution environment from the current process plus requested overrides, appends discovery arguments to the command, and runs it with `RunSingleCommand`. It then splits stdout into lines, filters lines matching the regex, synthesizes a test name and argument vector by substituting regex groups, calls `handler->AddTest`, and finally applies expanded property pairs through `handler->SetTestsProperties`.

## Dependencies
It depends on `cmTestDiscoveryArgs`, `cmCTestTestHandler`, `cmExecutionStatus`, `cmEnvironment`, `cmEnvironmentModification`, `cmSystemTools`, and `cmsys::RegularExpression`. Error propagation is done through `cmExecutionStatus::SetError`.

## Integration Points
This is a utility invoked by higher-level test commands that support discovery-mode semantics. Its output is not XML but mutation of the live `cmCTestTestHandler`, so it plugs directly into the CTest test registration pipeline before execution.

## Risks
Discovery assumes property vectors come in even-length key/value pairs and that stdout format is stable enough for regex matching and replacement. A discovery command that succeeds but changes output shape can silently yield zero tests, and environment modification failures short-circuit without much contextual recovery.

## Test/Build Signals
The main signals are command execution success, regex compilation, non-error handler mutations, and any status error text written back to the caller. Build-time coupling is small because the file exposes a single free function.
