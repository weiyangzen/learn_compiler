# Research: sources/cmake/Tests/RunCMake/CMP0163/CMP0118-NEW/CMP0163-WARN-Test2b-stderr.txt

## Purpose
This stderr fixture is a focused property assertion for `CMP0163-WARN-Test2b-stderr.txt`. Its entire job is to prove that the probed property resolves to `1` under the wrapper's chosen policy combination.

## Important APIs/Data Structures
A single anchored regex line representing the emitted property value. The important data structure is the ordered stderr transcript itself, represented as regex-escaped lines rather than executable code.

## Control Flow
The test body emits one property line and the harness compares it against this file. There is no secondary error block, so the fixture is testing state visibility rather than failure handling.

## Dependencies
It depends on the common test printing the property in exactly this shape and on the surrounding wrapper selecting the intended policy state before the probe runs.

## Integration Points
It integrates with CMP0163-WARN-Test2b.cmake and acts as the smallest possible golden file in the matrix.

## Risks
A one-line fixture is easy to maintain but easy to overfit. It cannot explain why the property changed, only that the visible value drifted.

## Test/Build Signals
The only signal is the anchored property value `1`. No generate-step failure marker appears in this file.
