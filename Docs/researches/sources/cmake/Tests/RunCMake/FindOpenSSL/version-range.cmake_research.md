# Research: sources/cmake/Tests/RunCMake/FindOpenSSL/version-range.cmake

## Purpose
This CMake script encodes a focused RunCMake test case for `FindOpenSSL`. It sets up module inputs, calls discovery or build commands, and asserts behavior through fatal errors, target checks, or emitted status output.

## Important APIs/Data Structures
Important CMake commands: `find_package`, `if`, `message`.

## Control Flow
The script is procedural CMake: it sets variables, then performs package discovery, conditional branching. Validation failures are surfaced directly through fatal or non-fatal diagnostic messages rather than deferred assertions.

## Dependencies
The file depends on `OpenSSL REQUIRED COMPONENTS Crypto`, `OpenSSL 0.9...${upper_version}.0 COMPONENTS Crypto`, `OpenSSL ${range} COMPONENTS Crypto`, `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindOpenSSL` version negotiation tests; the generic `RunCMake` test driver; peer fixtures such as `RunCMakeTest.cmake`, `RunCMakeTest.cmake`.

## Risks
Key risks: version and policy assertions can become stale when upstream CMake behavior changes; small diagnostic text changes can break golden-output expectations.

## Test/Build Signals
Test and build signals: primary signal is whether package discovery succeeds and which variables/targets are set.
