# Research: sources/cmake/Tests/RunCMake/CMP0118/CMakeLists.txt

## Purpose
Golden text artifact used by the RunCMake harness.

## Important APIs/Data Structures
Text-only oracle with no callable API.
Policy markers visible in this file: CMP0115

## Control Flow
The harness compares produced text against this file. Preview: `cmake_minimum_required(VERSION 3.19) | cmake_policy(SET CMP0115 NEW)  # CMP0115 is correct here (for reducing error-output)! | project(${RunCMake_TEST} NONE) | include(${RunCMake_TEST}.cmake NO_POLICY_SCOPE)`.

## Dependencies
Paired with same-stem driver files.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Consumed by the local RunCMake case.

## Risks
High sensitivity to formatting drift.

## Test/Build Signals
4 lines, 202 characters.
Listed source size: 202 bytes.
