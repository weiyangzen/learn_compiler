# Research: sources/cmake/Tests/RunCMake/CMP0150/CMakeLists.txt

## Purpose
Golden text artifact used by the RunCMake harness.

## Important APIs/Data Structures
Text-only oracle with no callable API.
Policy markers visible in this file: None declared in this file.

## Control Flow
The harness compares produced text against this file. Preview: `cmake_minimum_required(VERSION 3.25) | project(${RunCMake_TEST} NONE) | find_package(Git REQUIRED) | function(execGitCommand workDir)`.

## Dependencies
Paired with same-stem driver files.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Consumed by the local RunCMake case.

## Risks
High sensitivity to formatting drift.

## Test/Build Signals
28 lines, 1010 characters.
Listed source size: 1010 bytes.
