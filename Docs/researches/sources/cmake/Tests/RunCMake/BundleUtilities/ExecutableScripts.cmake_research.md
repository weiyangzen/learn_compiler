# Research: sources/cmake/Tests/RunCMake/BundleUtilities/ExecutableScripts.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `include, set, function` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Defined helpers: `check_script()` Primary commands: `include()`, `set()`, `function()`, `fixup_bundle_item()`, `endfunction()`, `check_script()` Named artifacts: `/test.app/script.s`, `/test.app`

## Control Flow
Execution enters through helper definitions such as `check_script()` and then follows the file-level statements that call them.

## Dependencies
Dependencies visible in the file include `include(BundleUtilities)`, `/test.app/script.s`, `/test.app`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that the file is narrowly scoped, but its value depends on neighboring harness logic staying aligned with the encoded expectation.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
