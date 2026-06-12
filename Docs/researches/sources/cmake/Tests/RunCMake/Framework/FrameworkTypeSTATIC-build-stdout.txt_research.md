# Research: sources/cmake/Tests/RunCMake/Framework/FrameworkTypeSTATIC-build-stdout.txt

## Purpose
This golden `stdout` file captures the expected observable output for a RunCMake scenario. The harness compares actual execution against it to verify diagnostics, policy messages, or command success/failure states.

## Important APIs/Data Structures
The relevant data structure is the literal golden text that the harness matches. Representative content includes `/Framework(: Mach-O universal binary with [0-9]+ architectures| \(for architecture [^\)]+\))?:[^; ]+current ar archive random library`.

## Control Flow
There is no executable control flow in the file itself; its line ordering matters because the harness treats this exact text as the expected external behavior of a paired scenario.

## Dependencies
The file depends on `paired scenario script or harness that consumes this literal content`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with framework layout and consumption tests on Apple-style bundle structures; peer files in the same scenario directory.

## Risks
Key risks: golden outputs are highly sensitive to wording, whitespace, and policy-message changes.

## Test/Build Signals
Test and build signals: golden file begins with `/Framework(: Mach-O universal binary with [0-9]+ architectures| \(for architecture [^\)]+\))?:[^`.
