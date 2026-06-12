# Research: sources/cmake/Tests/RunCMake/FindRuby/System/FailExact-stderr.txt

## Purpose
This golden `stderr` file captures the expected observable output for a RunCMake scenario. The harness compares actual execution against it to verify diagnostics, policy messages, or command success/failure states.

## Important APIs/Data Structures
The relevant data structure is the literal golden text that the harness matches. Representative content includes `Could NOT find Ruby \(missing:[^)]*\) \(Required[^)]*"1\.9\.9"\)`.

## Control Flow
There is no executable control flow in the file itself; its line ordering matters because the harness treats this exact text as the expected external behavior of a paired scenario.

## Dependencies
The file depends on `RunCMakeTest.cmake`, `FrameworkSystemIncludeTest.cmake`, `NoSystem-stderr.txt`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with peer fixtures such as `RunCMakeTest.cmake`, `FrameworkSystemIncludeTest.cmake`, `RunCMakeTest.cmake`, `NoSystem-stderr.txt`.

## Risks
Key risks: golden outputs are highly sensitive to wording, whitespace, and policy-message changes.

## Test/Build Signals
Test and build signals: golden file begins with `Could NOT find Ruby \(missing:[^)]*\) \(Required[^)]*"1\.9\.9"\)`.
